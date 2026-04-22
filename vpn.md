---
title: VPN入門
theme: black
highlightTheme: monokai
---

# VPN入門

仕組みからユースケースまでざっくり理解する

Note:
今日はVPNとは何か、なぜ使うのか、どう使うのかをざっくり説明します。

---

## まず普通の通信を知る

インターネット上のデータは**素のまま**多数のサーバーを経由して届く

あなた → ルーター → ISP → ... → 目的地

<!-- .element: class="fragment" -->
<span style="color:#e74c3c;">途中で誰かに見られる可能性がある</span>

Note:
まずVPNを理解する前に、普通の通信がどういうものかを押さえておく必要があります。

---

## VPNとは？

**Virtual Private Network**

- インターネット上に**仮想の専用トンネル**を作る技術 <!-- .element: class="fragment" -->
- トンネル内の通信は**暗号化**される <!-- .element: class="fragment" -->
- 外から中身は見えない <!-- .element: class="fragment" -->

Note:
VPNはVirtual Private Networkの略です。
公衆のインターネット回線を使いながら、あたかも専用線でつながっているかのような環境を作ります。

---

## トンネリングのイメージ

VPNなし

`あなた ──── 危険な道 ──── 目的地`

VPNあり <!-- .element: class="fragment" -->

`あなた ══[暗号化トンネル]══ 目的地` <!-- .element: class="fragment" -->

<span style="color:#2ecc71;">トンネルの中身は外からは見えない</span> <!-- .element: class="fragment" -->

Note:
VPNのトンネリングとは、データをカプセル化して別のプロトコルで包むことです。

---

## VPNを使うメリット

- 通信内容を**盗聴から守る** <!-- .element: class="fragment" -->
- IPアドレスを**隠せる**（プライバシー保護） <!-- .element: class="fragment" -->
- 地理的制限を**回避できる** <!-- .element: class="fragment" -->
- 社内ネットワークに**外から安全につなげる** <!-- .element: class="fragment" -->

Note:
主なメリットは4つです。特にリモートワークの文脈では社内ネットワークへの安全なアクセスが重要です。

---

## 主なユースケース

| シーン | 用途 |
|--------|------|
| リモートワーク | 社内システムへ安全にアクセス |
| フリーWi-Fi | カフェ等での通信を保護 |
| 海外出張 | 国内サービスを利用する |
| セキュリティ要件 | 通信ログの保護・コンプライアンス対応 |

Note:
ユースケースは大きく4つ。エンジニアとして特に関わるのはリモートワークとセキュリティ要件の2つです。

---

## VPNの主な種類

- **リモートアクセスVPN**  
  個人が社内ネットワーク等に接続する。最も一般的。 <!-- .element: class="fragment" -->

- **サイト間VPN（拠点間VPN）**  
  本社と支社など、拠点同士をつなぐ。企業向け。 <!-- .element: class="fragment" -->

- **商用VPNサービス**  
  NordVPN, ExpressVPNなど。プライバシー保護・IP隠蔽目的。 <!-- .element: class="fragment" -->

Note:
VPNには大きく3種類あります。エンジニアとしてよく触れるのはリモートアクセスVPNです。

---

## VPNの注意点

- **万能ではない** — 接続先サイト自体の問題は守れない <!-- .element: class="fragment" style="color:#e74c3c;" -->
- **速度が落ちる** — 暗号化・迂回のオーバーヘッド <!-- .element: class="fragment" style="color:#e74c3c;" -->
- **VPNサービス自体を信頼する必要がある** — ログを取っている業者も存在 <!-- .element: class="fragment" style="color:#e74c3c;" -->
- **法的制限がある国もある** — 渡航先のルールを確認 <!-- .element: class="fragment" style="color:#e74c3c;" -->

Note:
VPNは万能な魔法ではありません。注意点もきちんと押さえておきましょう。

---

## まとめ

- VPNは通信を**暗号化トンネル**で守る技術 <!-- .element: class="fragment" -->
- 盗聴防止・IP隠蔽・拠点間接続など幅広く使われる <!-- .element: class="fragment" -->
- リモートワークでは**ほぼ必須**の技術 <!-- .element: class="fragment" -->
- 万能ではない。目的に合った使い方が重要 <!-- .element: class="fragment" -->

<span style="color:#2ecc71;">VPNを正しく理解して、安全な通信を。</span> <!-- .element: class="fragment" -->

Note:
まとめです。VPNは現代のネットワーク運用において非常に重要な技術です。
仕組みを理解した上で適切に使いましょう。
