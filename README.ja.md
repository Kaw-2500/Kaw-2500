<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark-v3.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light-v3.svg">
  <img alt="Kawa — ゲームプログラマー、個人のAI研究者、Web開発者（日本）" src="assets/banner-dark-v3.svg" width="100%">
</picture>

<p align="center">
  <a href="https://kawagame.com"><img alt="kawagame.com" src="https://img.shields.io/badge/kawagame.com-24292f?style=for-the-badge" width="191"></a>
  <a href="https://x.com/Kawa_GameDev"><img alt="X" src="https://img.shields.io/badge/@Kawa__GameDev-24292f?style=for-the-badge&logo=x&logoColor=white" width="237"></a>
  <a href="https://kawagame.com/chat/"><img alt="加賀AIチャット" src="https://img.shields.io/badge/Kaga_AI_chat-24292f?style=for-the-badge" width="171"></a>
  <a href="https://store.steampowered.com/app/4956850/SatelliteMemory/"><img alt="Steam" src="https://img.shields.io/badge/Steam-24292f?style=for-the-badge&logo=steam&logoColor=white" width="125"></a>
</p>

<p align="center"><a href="https://github.com/Kaw-2500">English</a> | <b>日本語</b></p>

## ゲーム

<p align="center">
<a href="https://store.steampowered.com/app/4956850/SatelliteMemory/"><img width="270" src="assets/satellitememory.jpg" alt="SatelliteMemory"></a>
<a href="https://www.freem.ne.jp/win/game/33988"><img width="270" src="assets/dream-run.jpg" alt="Dream Run"></a>
<a href="https://unityroom.com/games/hayaimonogati"><img width="270" src="assets/hayaimonogati.jpg" alt="早い者勝ちリバーシ"></a>
</p>

- **SatelliteMemory**: Steamで配信中。技術リードを担当。
- **Dream Run**: GMTK Game Jamで4日間で制作。ふりーむ！ブラウザゲーム大賞2025で15位。
- **早い者勝ちリバーシ**: ターンのないリアルタイムリバーシ。プレイ回数1万回以上。

## AI

<table>
<tr>
<td width="50%" valign="top">
<h3>Shiritori</h3>
パラメータ数0.5Bの日本語言語モデルを、ゼロから構築・学習。事前学習済みの重みは使わず、トークナイザーも自作。<br><br>
<b>構成</b>: GPT型デコーダー、24層、d_model 1280、20ヘッド<br>
<b>ブロック</b>: SwiGLU, RMSNorm, RoPE<br>
<b>トークナイザー</b>: 自作SentencePiece BPE、32k<br>
<b>学習</b>: 約110億トークン、コンテキスト長2048<br>
<b>ベンチマーク</b>: <a href="https://x.com/Kawa_GameDev/status/2118874774667714577">Rakuda v2</a>: Elo 669 (Qwen2.5-0.5B-Instruct: 553)
</td>
<td width="50%" valign="top">
<h3>Looped Transformer</h3>
層のブロックをループで繰り返し使い、同じパラメータ数のまま実質的な深さを増やす。
</td>
</tr>
</table>

## Web

### [加賀AIチャット](https://kawagame.com/chat/)

一般公開しているAIチャット。設計から開発、運用まで一人で担当。

<p align="center">
<a href="https://kawagame.com/chat/"><img width="410" align="top" src="assets/kaga-chat-casual-ja.jpg" alt="加賀AIチャット：雑談"></a>
<a href="https://kawagame.com/chat/"><img width="410" align="top" src="assets/kaga-chat-news-ja.jpg" alt="加賀AIチャット：最新ニュースを調べて追加の質問にも回答"></a>
</p>

- Cloudflare Pages Functions、Workers、Durable Objectsで構築
- 複数のAIプロバイダーを使い分け、使えないときは自動で切り替え
- Web検索、画像入力、Deep Researchモード
- 30分ごとに稼働チェック、[ステータスページ](https://kawagame.com/chat/status)を公開
- 大規模な分散型Bot攻撃を受けたときも素早く食い止めて復旧し、セキュリティを強化

## ツール

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=unity%2Ccs%2Cpy%2Cpytorch%2Cgit%2Cgithub%2Ccloudflare&theme=light">
    <img alt="Unity, C#, Python, PyTorch, Git, GitHub, Cloudflare" src="https://skillicons.dev/icons?i=unity%2Ccs%2Cpy%2Cpytorch%2Cgit%2Cgithub%2Ccloudflare&theme=dark">
  </picture>
</p>
