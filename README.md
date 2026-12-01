# agi-newprof — vídeo do YouTube → análise → vídeo completo + 3 reels

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## 📖 Guia de uso

Guia completo (landing + passo a passo + os 5 vídeos): **https://linnoff88-dev.github.io/arckhe-agi-newprof/guia/**

## O que é

Pipeline local ARCKHÉ AI que transforma um vídeo do YouTube em: análise do conteúdo, um vídeo completo
narrado (16:9 e 9:16) e três reels 9:16, com imagens do **arckheimg** (flux2-klein), clipes-herói
image-to-video da **Agnes**, narração **arckhevox** (voz rachel) e render **HyperFrames**, entregues
no Telegram (@arckhev3bot).

Primeiro caso: "GPT-6 Astra Doesn't Need Your Instructions Anymore" (Nate B. Jones, 2026-09-06).

## Estrutura

- `build.mjs` — gerador de composição HyperFrames (`--video principal|reel1..3 [--vertical] [--out dir]`).
- `tools/` — `gen_img.py` (arckheimg), `agnes_clip.py` (Agnes), `narrar_vc.py` (arckhevox), `escrever_txt.py`, `enviar.py` (Telegram).
- `scripts/roteiro.json` — fonte única do texto (tela + fala) dos 4 vídeos; `SCRIPT-*.md` gerados.
- `scripts/render.sh` — espera a narração, faz lint e renderiza em alta.
- `guia/` — página landing+guia (GitHub Pages) com os vídeos em versão web.
- `capa/capa.png` — capa oficial do catálogo.
- `FALHAS.md` — registro de falhas (uma linha por falha).

Os assets pesados (imagens, WAVs, masters em alta) vivem em `~/projetos/output/arckhe-agi-newprof/`.
