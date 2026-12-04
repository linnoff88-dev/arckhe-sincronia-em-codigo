# sincronia-em-codigo — Relógio único

[![Relógio único](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-sincronia-em-codigo/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## O que é

Em vídeo feito com código, o problema mais comum é o descompasso: o som chega um pouco antes, o número na tela não bate com a animação, e cada episódio novo exige mexer em tudo de novo. Este kit junta três ideias que resolvem isso: **um relógio único** (uma lista de eventos com tempo, que a imagem, o contador e o som leem), **som feito em código** (batidas, estalos e pancadas gerados na hora, sem banco de efeitos) e **série trocando uma linha** (cada episódio é uma cópia do molde em que só um arquivo muda). Vem com uma demo pronta em HyperFrames. Para usar: Node.js e ffmpeg.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-sincronia-em-codigo/guia/**

## Começar

```bash
git clone https://github.com/linnoff88-dev/arckhe-sincronia-em-codigo.git
cd sincronia-em-codigo/exemplo
node ferramentas/som.mjs
npx --yes hyperframes@0.9.37 check
npx --yes hyperframes@0.9.37 render . -o renders/exemplo.mp4 --fps 30
```

## O processo, do início ao fim

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Escrever a lista de eventos do vídeo | `js/linha.js` com `batidas()` e `relogio()` | 🧠 você ou 🤖 agente |
| 2 | Desenhar a partir do tempo | `R.contar(t)`, `R.fase(t)`, `R.desde(t)` no seu `tela.js` | 🧠 / 🤖 |
| 3 | Gerar o som da mesma lista | `node ferramentas/som.mjs` | ⚙️ script |
| 4 | Pôr episódios na planilha | `serie/episodios.csv` | 🧠 você |
| 5 | Criar o episódio | `node serie/serie.mjs novo` | ⚙️ script |
| 6 | Render | `npx --yes hyperframes@0.9.37 render . -o renders/ep.mp4` | ⚙️ script |
| 7 | Aprovar e publicar | `node serie/serie.mjs status <slug> aprovado` | 🧠 você |

Levar para outro projeto: `node copiar-kit.mjs <pasta do projeto>`.

## O que tem aqui

| Peça | O que faz |
|---|---|
| `relogio/relogio.js` | A lista de eventos e as perguntas sobre o tempo (`contar`, `fase`, `ultimo`, `proximo`, `desde`, `entre`) |
| `som/sintese.mjs` | Sons em código (batida, fatia, estalo, baque, grão, molhado, plop), mixagem, WAV, −15 LUFS |
| `serie/serie.mjs` | Episódio por linha do CSV, com status |
| `exemplo/` | Demo "100 batidas" em HyperFrames |
| `copiar-kit.mjs` | Copia relógio e som para `<projeto>/kit/` |

Exemplo aplicado das três ideias: [reel-asmr-cortes](https://github.com/linnoff88-dev/arckhe-reel-asmr-cortes).

Licença MIT. Fontes (OFL) com a licença em `exemplo/fontes/`.
