# Soja — Crescimento Visual (100 dias) — PWA

Simulador **PWA** 100% offline do crescimento da soja (100 dias) com visualização da haste, trifólios, flores/vagens e desfolha.

## Estrutura
- `index.html` — App PWA (Canvas, sem dependências externas)
- `manifest.webmanifest` — Manifesto PWA
- `sw.js` — Service Worker (cache offline)
- `assets/icon-192.png`, `assets/icon-512.png` — Ícones

## Como publicar na Vercel (via GitHub)

1. **Crie um repositório** no GitHub (ex.: `soja-growth-pwa`).
2. **Envie estes arquivos** para o repositório (raiz, sem subpastas adicionais).
3. Acesse **https://vercel.com/import** (ou “Add New → Project” na Vercel) e conecte seu GitHub.
4. Selecione o repositório e clique em **Deploy**.
5. Ao terminar, você ganha uma URL do tipo `https://NOME.vercel.app`.

> Dica: cada push no GitHub cria uma nova **Preview**; a branch `main` vira **Production** quando você promover.

### Alternativa: Vercel CLI
```bash
npm i -g vercel
vercel
```
Responda ao assistente. Quando terminar, ele mostra a URL pública.

## Como testar localmente
```bash
# Python 3
python -m http.server 5173

# Abra no navegador
http://localhost:5173
```

> **PWA:** a instalação como app aparece após acessar a página (Chrome/Edge/Android).

## Observações
- O app não usa rotas; `index.html` na raiz é suficiente (não precisa de build).
- Se alterar arquivos e quiser forçar atualização nos clientes, troque o nome do cache no `sw.js` (ex.: `soja-growth-pwa-v2`).

Bom deploy! 🌱
