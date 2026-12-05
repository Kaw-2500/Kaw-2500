<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark-v3.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light-v3.svg">
  <img alt="Kawa — game programmer, independent AI researcher, web developer, Japan" src="assets/banner-dark-v3.svg" width="100%">
</picture>

<p align="center">
  <a href="https://kawagame.com"><img alt="kawagame.com" src="https://img.shields.io/badge/kawagame.com-24292f?style=for-the-badge" width="191"></a>
  <a href="https://x.com/Kawa_GameDev"><img alt="X" src="https://img.shields.io/badge/@Kawa__GameDev-24292f?style=for-the-badge&logo=x&logoColor=white" width="237"></a>
  <a href="https://kawagame.com/en/chat/"><img alt="Kaga AI chat" src="https://img.shields.io/badge/Kaga_AI_chat-24292f?style=for-the-badge" width="171"></a>
  <a href="https://store.steampowered.com/app/4956850/SatelliteMemory/"><img alt="Steam" src="https://img.shields.io/badge/Steam-24292f?style=for-the-badge&logo=steam&logoColor=white" width="125"></a>
</p>

<p align="center"><b>English</b> | <a href="README.ja.md">日本語</a></p>

## Games

<p align="center">
<a href="https://store.steampowered.com/app/4956850/SatelliteMemory/"><img width="270" src="assets/satellitememory.jpg" alt="SatelliteMemory"></a>
<a href="https://www.freem.ne.jp/win/game/33988"><img width="270" src="assets/dream-run.jpg" alt="Dream Run"></a>
<a href="https://unityroom.com/games/hayaimonogati"><img width="270" src="assets/hayaimonogati.jpg" alt="早い者勝ちリバーシ"></a>
</p>

- **SatelliteMemory**: Out now on Steam. Technical lead.
- **Dream Run**: Built in 4 days for GMTK Game Jam. #15 at the Freem! 2025 Browser Game Awards.
- **早い者勝ちリバーシ**: Real-time reversi with no turns. Played 10,000+ times.

## AI

<table>
<tr>
<td width="50%" valign="top">
<h3>Shiritori</h3>
A 0.5B-parameter Japanese language model, built and trained from scratch: no pretrained weights, my own tokenizer.<br><br>
<b>Architecture</b>: GPT-style decoder, 24 layers, d_model 1280, 20 heads<br>
<b>Blocks</b>: SwiGLU, RMSNorm, RoPE<br>
<b>Tokenizer</b>: Custom SentencePiece BPE, 32k<br>
<b>Training</b>: ~11B tokens, 2048 context<br>
<b>Benchmark</b>: <a href="https://x.com/Kawa_GameDev/status/2118874774667714577">Rakuda v2</a>: Elo 669 (Qwen2.5-0.5B-Instruct: 553)
</td>
<td width="50%" valign="top">
<h3>Looped Transformer</h3>
A block of layers runs in a loop, so the model gets more effective depth from the same parameters.
</td>
</tr>
</table>

## Web

### [Kaga AI chat](https://kawagame.com/en/chat/)

A public AI chat, designed, built and run solo.

<p align="center">
<a href="https://kawagame.com/en/chat/"><img width="410" align="top" src="assets/kaga-chat-casual-crop.jpg" alt="Kaga AI chat: casual conversation"></a>
<a href="https://kawagame.com/en/chat/"><img width="410" align="top" src="assets/kaga-chat-news-crop.jpg" alt="Kaga AI chat: researching the latest news with follow-ups"></a>
</p>

- Cloudflare Pages Functions, Workers and Durable Objects
- Routes across multiple AI providers, switching automatically when one is unavailable
- Web search, image input and a Deep Research mode
- Health checks every 30 minutes, public [status page](https://kawagame.com/chat/status)
- When it was hit by a large-scale distributed bot attack, I contained it fast, restored it, and came out with stronger security

## Tools

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=unity%2Ccs%2Cpy%2Cpytorch%2Cgit%2Cgithub%2Ccloudflare&theme=light">
    <img alt="Unity, C#, Python, PyTorch, Git, GitHub, Cloudflare" src="https://skillicons.dev/icons?i=unity%2Ccs%2Cpy%2Cpytorch%2Cgit%2Cgithub%2Ccloudflare&theme=dark">
  </picture>
</p>
