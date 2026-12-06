# Home Guardian

iPhoneを中心に設計した、GitHub Pages向けのP2Pスマートホーム見守りPWAです。

## iPhoneへのインストール
1. GitHub PagesでHTTPS公開します。
2. iPhoneのSafariで公開URLを開きます。
3. 共有ボタン →「ホーム画面に追加」→「Webアプリとして開く」を有効にして追加します。
4. ホーム画面のHome Guardianアイコンから起動します。

iOSのホーム画面用にPNG形式のApple Touch Icon（icon-180.png）を用意し、ブラウザー用SVGアイコンと分けています。

## 公開方法
Settings → Pages → Deploy from a branch → mainブランチのルートを指定します。公開URLをカメラ側とモニター側で開き、カメラ側でルームを作成してIDとPINを共有し、接続要求を手動承認します。

## 構成
- WebRTC：映像・音声・データを端末間で直接通信
- PeerJS Cloud：ピア発見とシグナリングの仲介
- TensorFlow.js COCO-SSD：人・犬・猫の物体検知
- PoseNet：姿勢の補助的な推定
- IndexedDB：イベントメタデータを端末内保存
- PWA：manifest、Service Worker、iOS用アイコン

## iPhone / PWA上の制約
- カメラ・マイクはHTTPSとユーザー操作による許可が必要です。
- iOSはバックグラウンド動作を制限するため、画面ロック中やアプリ切替中の映像配信継続は保証されません。
- Wake Lockは画面消灯を抑える機能で、バックグラウンド実行を保証しません。
- 初回AIモデル読み込みにはインターネット接続が必要です。PWAシェルのキャッシュだけでAIモデル全体がオフライン動作するわけではありません。
- PeerJS Cloudは公開シグナリングサービスであり、可用性を保証しません。
- 15分期限はブラウザー内タイマーであり、サーバー側で強制終了する仕組みではありません。
- 姿勢推定は補助情報であり、転倒の確定判定や緊急通報の代替にはなりません。
- 撮影対象者の同意を得て、撮影中と分かる状態で使用してください。
