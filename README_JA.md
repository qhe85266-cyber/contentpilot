# ContentPilot · コンテンツ制作ワークスペース

[简体中文](README.md) · [English](README_EN.md) · 日本語

1 枚の商品写真をもとに、小紅書の投稿文、抖音の 15 秒動画の絵コンテ、Bilibili の構成案を作成できます。キャンバスで表紙を比較し、スマートフォンでの見え方を確認してから下書きに保存します。

**[水出し茶ボトルの制作例](demo/contentpilot-tea/README.md)** · [ローカルで起動](#ローカルで起動) · [モデル設定ガイド（中国語）](本地使用说明.md) · [MIT ライセンス](LICENSE)

![水出し茶ボトルの下書き一覧。投稿先ごとに表紙、本文、ハッシュタグを表示](demo/contentpilot-tea/发布排版草稿箱.png)

## 制作例を試す

[制作例](demo/contentpilot-tea/README.md)には中国語のプロンプト、3 媒体向けの原稿、2 枚の生成画像、投稿カレンダーの画面を収録しています。ファイルの閲覧にアプリのインストールやモデルの契約は不要です。

1. [企画原稿](demo/contentpilot-tea/AI%20策划原稿.md)から小紅書向けのタイトル、本文、ハッシュタグをコピーします。
2. [窓辺の写真](demo/contentpilot-tea/生成图/02-窗边场景.png)を表紙にし、2 枚目は[スタジオ風の画像](demo/contentpilot-tea/生成图/01-电商主图.png)でボトルの細部を見せます。
3. 「排版工坊」で小紅書の画像投稿を選び、原稿と画像を追加します。スマートフォンのプレビューを確認し、「存入草稿箱」で保存します。
4. 「发布排期 → 排版草稿箱」で結果を確認します。制作例のカレンダーにある 10 件はローカルのサンプルで、実際の投稿は行っていません。

## ローカルで起動

macOS に Python 3、Node.js、Compose v2 対応の Docker Desktop をインストールします。初回起動時にイメージを取得し、フロントエンドとバックエンドをビルドして `.local-run/` に設定を作成します。

```sh
git clone https://github.com/qhe85266-cyber/contentpilot.git
cd contentpilot
./启动本地版.command --start
```

[ワークスペース](http://localhost:8080/zh-CN)または[レイアウト編集画面](http://localhost:8080/zh-CN/ai-social?tab=publisher)を開きます。`./启动本地版.command --status` で稼働状況を確認できます。`./启动本地版.command --stop` でデータを残したまま停止できます。

ローカル版は管理者として自動ログインするため、信頼できる端末でのみ利用してください。新しい文章や画像の生成には CLI または API の設定が必要です。選択したサービスに入力文や参考画像が送信され、料金が発生する場合があります。実際の投稿には投稿先アカウントの認証も必要です。

## 主な機能と画面

| 作業 | 画面 |
| --- | --- |
| 媒体ごとに原稿を作成し、Word、PDF、HTML、CSV、Markdown に書き出す | [企画](showcase/images/planner.webp) · [エクスポート](showcase/images/chat-export.webp) |
| 商品画像を生成し、光や背景、アングルを比較する | [スタジオ](showcase/images/workspace.webp) · [キャンバス](showcase/images/canvas.webp) · [バリエーション](showcase/images/remix.webp) |
| 表紙や本文を確認し、下書きと投稿予定を管理する | [レイアウト](showcase/images/layout-workshop.webp) · [週間カレンダー](demo/contentpilot-tea/发布排期周历.png) |
| 作業ごとにモデルを選び、制作ツールを管理する | [モデル](showcase/images/models-hub.webp) · [スキル](showcase/images/skills-catalog.webp) |

## ソースコードとクレジット

- [Next.js フロントエンド](project/aitoearn-web) · [NestJS バックエンド](project/aitoearn-backend) · [ローカルモデルとの連携](scripts/local-bridge.mjs)
- リポジトリのルートで `node --test scripts/local-bridge.test.mjs` を実行できます。模擬 CLI を使うため、モデルにログインせずにモデル選択、メディア設定、ローカル API の認証を確認できます。
- ContentPilot は [PostPilot](https://github.com/hxy940219220-collab/postpilot) と [AiToEarn](https://github.com/yikart/AiToEarn) をベースにしています。本リポジトリにはローカル起動設定、キャンバスでの画像参照、モデル選択、水出し茶ボトルの制作例を収録しています。著作権表示と利用条件は [LICENSE](LICENSE) をご覧ください。
