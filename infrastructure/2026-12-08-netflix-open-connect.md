---
title: "NetflixのCDN「Open Connect」の中身を覗いてみる"
date: 2026-12-08
tags: [cdn, netflix, freebsd, nginx, network]
category: infrastructure
author: yoshioka0101
published: false
---

<!-- markdownlint-disable-next-line MD025 -->
# NetflixのCDN「Open Connect」の中身を覗いてみる

## 概要

この記事は〇〇 Advent Calendar 2026 の8日目です。

Netflixの映像は、ほぼすべてが自前のCDN「Open Connect」から届いています。
AkamaiやCloudFrontのような汎用CDNとは設計の前提がかなり違っていて、調べると面白いポイントがたくさんあります。

この記事では、公開されている資料をもとに次の5点を見ていきます。

1. なぜ自前CDNを作ったのか
2. 再生ボタンを押してから映像が届くまでの流れ
3. 「先に置いておく」キャッシュ戦略
4. 1台で400Gbpsを出すサーバーの中身
5. ライブ配信への対応

## 目次

- [Open Connectとは](#open-connectとは)
- [全体アーキテクチャ：制御と配信を分ける](#全体アーキテクチャ制御と配信を分ける)
- [普通のCDNとの違い：先に置いておく](#普通のcdnとの違い先に置いておく)
- [OCAの中身：FreeBSD + nginx で1台400Gbps](#ocaの中身freebsd--nginx-で1台400gbps)
- [ISPとの関係：IXに置くか、ISPの中に置くか](#ispとの関係ixに置くかispの中に置くか)
- [ライブ配信への拡張](#ライブ配信への拡張)
- [まとめ](#まとめ)

## Open Connectとは

Open Connectは、Netflixが2011年に始めた動画配信専用のCDNです。
現在は動画トラフィックの100%をここから配信しています。

それ以前のNetflixは、Akamai・Level 3・Limelightという3社の商用CDNに配信を任せていました。
自前化した理由は大きく3つです。

- **規模**：Netflixは各ISPのトラフィックの大きな割合を占めるようになり、ISPと直接協力する必要が出てきた。
  商用CDN側の設備増強も需要に追いつかなくなっていた
- **制御**：TCPの輻輳制御やHTTPモジュールまで、動画配信向けに自由にチューニングしたかった
- **コスト**：発表当時の文章では、規模と成長を考えると自前で持つほうが経済的に合う、と説明されている

2011年の発表時点では、Open Connect経由の配信は全体の約5%でした。
そこから数年かけて商用CDNから移行しています。

## 全体アーキテクチャ：制御と配信を分ける

Open Connectは、どのサーバーから配るかを決める「コントロールプレーン」と、実際に映像を運ぶ「データプレーン」に分かれています。
前者はAWS上、後者が世界中に置かれたOCAです。

```mermaid
flowchart LR
    Client["クライアント<br/>テレビ・スマホなど"]
    subgraph CP["コントロールプレーン（AWS）"]
        Playback["再生サービス<br/>認可と必要なファイルを確認"]
        Steering["ステアリングサービス<br/>距離・健全性・在庫でOCAを選ぶ"]
    end
    subgraph DP["データプレーン（Open Connect）"]
        Embedded["ISP内のOCA（embedded）<br/>ISPの網内に無償で設置"]
        IX["IXのOCA<br/>IXでISPとピアリング"]
    end
    Client -->|① 再生| Playback
    Playback --> Steering
    Steering -->|② 選んだOCAのURLを返す| Client
    Client -->|③ 動画を取得| Embedded
    Embedded -.->|経路・状態・在庫を報告| Steering
    IX -.->|経路・状態・在庫を報告| Steering
```

再生ボタンを押したときの流れは次の通りです。

1. 各OCAは、自分の健全性・BGPで学習した経路・保持しているファイルを、AWS上のサービスへ定期的に報告している
2. ユーザーが再生を押すと、AWS上の再生サービスが認可と必要なファイルを確認する
3. ステアリングサービスが、ファイルの有無・健全性・ネットワーク上の近さからOCAを選び、URLを生成してクライアントへ返す
4. クライアントはそのURLのOCAから、HTTPSで直接動画を取得する

AWSは「どこから配るか」を決めるだけで、動画のバイトは一切通りません。

## 普通のCDNとの違い：先に置いておく

いちばん大きな違いは、Open Connectが「リクエストが来てから取りに行く」のではなく「見られる前に置いておく」CDNだという点です。

一般的なCDNはプル型です。エッジにキャッシュがなければオリジンへ取りに行き、ヒットしたものが残ります。
これに対してNetflixは、どの作品がいつどこで見られるかを予測し、各サーバーに配置するファイルを事前に決めます。
Netflixの資料では、これで上流ネットワークの負荷が「数桁」減ると説明されています。

これが成り立つのは、Netflixの配信物がカタログとして事前に決まっているからです。

- コンテンツの総量と人気度が事前に分かる
- 新作の公開日も分かっている
- 視聴のピーク時間帯も地域ごとに予測できる

そこで、コンテンツやソフトウェア更新の取り込み（fill）は、ISPごとに設定できるオフピークの時間帯「fill window」にまとめて行います。
サーバー同士でファイルを融通し合うことで、バックボーンの帯域も節約しています。

夜のうちに倉庫から店の棚へ補充しておき、昼間はお客さんに棚から渡すだけ、というイメージです。

## OCAの中身：FreeBSD + nginx で1台400Gbps

Open Connectの配信サーバーはOCA（Open Connect Appliance）と呼ばれ、FreeBSDとnginxをベアメタルで動かしています。
ハードウェアRAIDは使わず、ドライブが壊れたらそのドライブを切り離して稼働を続けます。
経路情報のやり取りにはBIRDを使っています。

用途別に、大容量のStorage、高スループットのFlash、小規模ISPや新興市場向けの低コストなGlobal、といった種類があります。

### ボトルネックはメモリ帯域

Drew Gallatin氏のEuroBSDConの発表によると、2021〜2022年時点の400G用サーバーは次の構成でした。

| 部品 | 構成 |
| --- | --- |
| CPU | AMD EPYC 7502P（Rome）32コア |
| メモリ | DDR4-3200 256GB、8チャネル、約150GB/s |
| ストレージ | 2TB NVMe × 18本 |
| PCIe | Gen4 128レーン |

400Gb/sはバイトに直すと50GB/sです。
ディスクからメモリへ読み込み、暗号化してNICへ書き出すと、メモリ帯域を何度も消費します。
発表では、400Gb/sを出すには約100GB/sのメモリ帯域と約64本のPCIe Gen4レーンが要るとされています。
実際、ソフトウェアで暗号化していた段階では240Gb/sでメモリ帯域に張り付いていました。

### データをユーザー空間に上げない

そこで、データをできるだけ動かさない仕組みを積み重ねています。

1. **非同期sendfile**：ファイルをカーネル内でそのままソケットへ渡す。ディスク読み込みを待たずに次の処理へ進む
2. **kTLS（kernel TLS）**：TLSの暗号化をカーネルで行い、HTTPSでもsendfileを使えるようにする。
   ユーザー空間で暗号化するよりCPUを約60%節約できる
3. **NICでのkTLSオフロード**：暗号化そのものをNICに任せ、メモリ帯域を節約する
4. **NUMAを意識した配置**：ディスク・メモリ・NICを同じノード内で完結させ、ノード間の転送を減らす

これらをすべて有効にすると、前述の構成で375Gb/sをCPU使用率53%で出せました。
逆にkTLSと非同期sendfileを切ると、CPU 100%でも約40Gb/sしか出なかったそうです。

### 改善はすべて上流へ

NetflixはFreeBSD-CURRENTに追従し、kTLSなどの改善をFreeBSD本体に取り込んでもらう方針を取っています。
独自フォークを抱えないことで、上流の改善もそのまま受け取れます。

## ISPとの関係：IXに置くか、ISPの中に置くか

OCAの置き場所は2通りあります。どちらもユーザーのすぐ近くから配信するための仕組みです。

| 設置場所 | 仕組み | 向いている相手 |
| --- | --- | --- |
| IX（インターネットエクスチェンジ） | Netflixが設置し、ISPとピアリングして配信する | どのISPとも接続できる |
| ISP内（embedded） | NetflixがOCAを無償提供し、ISPが電源・ラック・回線を用意する | 条件を満たすISP |

embedded型では、どの顧客をそのOCAへ向けるかをISP側が決められます。
故障したハードウェアはNetflixが監視し、無償で交換します。
ISPにとっては、Netflixのトラフィックを自社網の外から引き込まずに済むので、上位回線のコストを抑えられます。

2016年の研究「Open Connect Everywhere」では、Netflixがこの2つを地域ごとに使い分けている様子が分析されています。

## ライブ配信への拡張

「先に置いておく」戦略は、ライブ配信とは相性が悪いです。まだ起きていない試合は事前に配れません。
Netflixは2023年のコメディ特番「Chris Rock: Selective Outrage」を皮切りに、スポーツなどのライブ配信を広げてきました。

ライブでも配信網は同じOpen Connectです。
オンデマンドとライブで同じサーバーの容量を共有し、配信が終わったライブ映像はそのまま見逃し配信に使います。
プロトコルも、対応端末の多さを重視してUDP系ではなくHTTPSを使っています。

### Live Origin

クラウド上のエンコードパイプラインとOpen Connectの間には、自社製のオリジン「Live Origin」がいます。
AWSのEC2上で動くマイクロサービスです。

- 冗長化した複数のパイプラインからセグメントを受け取り、決まった順で正常なものを選ぶ
- セグメントの長さを一定にしているので、次のセグメントがいつ出るかを予測できる
- まだ無いセグメントへの要求には、有効期限付きの404を返す。
  Open Connectはその404を公開直前までキャッシュし、オリジンへの無駄な再要求を防ぐ
- 公開直前のセグメントへの要求は、404を返さずに接続を保持し、公開された瞬間に返す

OCA側も、もともと小さなオブジェクトの配信向けだったnginxのプロキシキャッシュを拡張しています。
ミリ秒単位のキャッシュや、リクエストを保持する仕組みが加わりました。

道のりは順調ではありませんでした。2024年11月のボクシング試合では、大量の同時接続で再生障害が起きています。
その後2025年のクリスマスにはNFLの試合5試合を独占配信するまでになっています。

## まとめ

Open Connectは「何を配るか分かっている」というNetflixの特性を前提に作られたCDNです。

- 予測してオフピークに配置するので、オリジンへの負荷がほとんどない
- 制御と配信を分け、どのOCAを使うかはAWS側が決める
- OCAはFreeBSDとnginxを限界まで磨き、1台で400Gbpsを出す
- ISPの中にサーバーを置き、ユーザーのすぐ近くから配る
- ライブ配信ではこの前提が崩れるので、オリジンとキャッシュの仕組みを作り足している

明日は〇〇さんの記事です。お楽しみに！

## 参考資料

- [Open Connect Overview（Netflix）](https://openconnect.netflix.com/Open-Connect-Overview.pdf)
- [Announcing the Netflix Open Connect Network（Netflix, 2012）](https://about.netflix.com/en/news/announcing-the-netflix-open-connect-network)
- [Open Connect Appliances（Netflix）](https://openconnect.netflix.com/en/appliances/)
- [Netflix content distribution through Open Connect（APNIC Blog）](https://blog.apnic.net/2018/06/20/netflix-content-distribution-through-open-connect/)
- [Why Netflix Chose NGINX as the Heart of Its CDN（F5/NGINX）](https://www.f5.com/company/blog/nginx/why-netflix-chose-nginx-as-the-heart-of-its-cdn)
- [Serving Netflix Video at 400Gb/s on FreeBSD（Drew Gallatin, EuroBSDCon 2021）](https://people.freebsd.org/~gallatin/talks/euro2021.pdf)
- [同 EuroBSDCon 2022 版](https://people.freebsd.org/~gallatin/talks/euro2022.pdf)
- [Netflix Case Study（FreeBSD Foundation）](https://freebsdfoundation.org/netflix-case-study/)
- [Open Connect Everywhere（Böttger et al., arXiv）](https://arxiv.org/abs/1606.05519v2)
- [Netflix Live Origin（Netflix Tech Blog 転載）](https://noise.getoto.net/2025/12/15/netflix-live-origin/)
- [Netflix Streaming to 100 Million Devices in Under 1 Minute（InfoQ）](https://www.infoq.com/news/2025/12/netflix-live-streaming-pipeline)
- [How Netflix Prepared to Go Live（TVBEurope）](https://www.tvbeurope.com/media-delivery/how-netflix-prepared-to-go-live)
- [Netflix Disruption Analysis, Nov 15 2024（ThousandEyes）](https://www.thousandeyes.com/blog/netflix-disruption-analysis-november-15-2024)
- [Scaling Live Streaming for the World（Sergey Fedorov, MWS'26）](https://www.3gpp.org/ftp/tsg_sa/WG4_CODEC/TSGS4_137-e/Inbox/Drafts/Plenary/Promotion/Netflix.pdf)
