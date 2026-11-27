# Feliz aniversário 💜

Site estático (sem build). Estrutura:

- `index.html` — página, estilos e script
- `assets/img/` — fotos em WebP (a ordem no array `IMGS` do `index.html` é a ordem dos slides)
- `assets/audio/` — música em AAC (.m4a)
- `assets/fonts/` — fontes locais (woff2)
- `vercel.json` — cache longo para `/assets/*` e cabeçalhos básicos

**Trocar uma foto ou a música:** coloque o arquivo novo em `assets/` com um **nome diferente**
(ex.: `09-v2.webp`) e atualize o caminho no `index.html`. Os arquivos de `assets/` são cacheados por
1 ano (`immutable`); reaproveitar o mesmo nome faria o navegador continuar mostrando a versão antiga.
