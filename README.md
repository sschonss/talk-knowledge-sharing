# Conhecimento Compartilhado — slides

**Slides (PT):** https://sschonss.github.io/talk-knowledge-sharing/
**Slides (EN):** https://sschonss.github.io/talk-knowledge-sharing/en/
**PDF (PT):** https://sschonss.github.io/talk-knowledge-sharing/knowledge-sharing.pdf
**PDF (EN):** https://sschonss.github.io/talk-knowledge-sharing/en/knowledge-sharing.pdf

Deck em [Marp](https://marp.app) da palestra **Conhecimento Compartilhado: por que ninguém aprende sozinho**.

- `slides.md`: o deck em português (38 slides, ~35 min, só slides). Os slides têm pouco texto. O roteiro e as fontes ficam nas **notas do apresentador** (`<!-- ... -->`).
- `slides.en.md`: the English translation (same 38 slides).
- `themes/aifa.css`: o mesmo tema das outras talks.
- `assets/`: foto.

O deploy no GitHub Pages roda a cada push na `main` (`.github/workflows/pages.yml`).

## Comandos

```bash
npm run dev     # servidor com preview ao vivo
npm run build   # dist/index.html (modo apresentador: tecla P)
npm run pdf     # dist/knowledge-sharing.pdf
npm run pptx    # dist/knowledge-sharing.pptx
```

Sem instalar nada:

```bash
npx -y @marp-team/marp-cli@4.2.3 --no-stdin slides.md --allow-local-files -o dist/index.html
```

## Pendências

- [ ] Trechos `[SUA HISTÓRIA]` / `[YOUR STORY]` nas notas: o Luiz preenche com casos reais.
- [ ] QR de feedback: gerar com os ids do Sessionize (`/pt-br/feedback/?t=<id>&e=<id>`) e trocar o placeholder do último slide.
