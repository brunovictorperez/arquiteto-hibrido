# Deploy no GitHub Pages · Arquiteto Híbrido

Pasta pronta para publicação do site em subdomínio próprio (ex.: `https://escola.perezarchitects.com.br/arquitetohibrido/`).

> **Atenção à grafia do domínio:** antes de configurar o DNS/CNAME, confirme se o domínio registrado é **`perezarchitects.com.br`** (com **t** em *architects*) ou **`perezarchitecs.com.br`** (sem **t**). Ajuste o registro exatamente conforme o domínio ativo no seu provedor.

## Estrutura desta pasta

```text
Site_GitHub_Deploy/
├── .nojekyll                      (evita que o GitHub Pages ignore pastas/arquivos)
├── README_DEPLOY_GITHUB.md        (este guia)
└── arquitetohibrido/
    ├── index.html                 (Página de vendas oficial · 100% caminhos relativos)
    ├── assets/                    (11 arquivos otimizados para web, sem espaços no nome)
    └── vsl-preview/
        └── index.html             (Player interativo da prévia cinética de 90s)
```

## Como publicar no GitHub Pages

### Opção A · Repositório único para o subdomínio `escola.*` (recomendada)
Use esta opção se você for publicar outros cursos em `/sketchupexpress`, `/mentoria`, etc.

1. Crie um repositório no GitHub (ex.: `escola-perez-architects`), público ou privado (com Pages ativo).
2. Faça upload do arquivo **`.nojekyll`** e da pasta **`arquitetohibrido/`** inteira na raiz do repositório.
3. No GitHub: **Settings → Pages → Build and deployment → Deploy from a branch** → selecione `main` e `/ (root)`.
4. Em **Custom domain**, informe seu subdomínio (`escola.perezarchitects.com.br`).
5. No provedor de DNS do domínio, crie um registro **CNAME**:
   - **Nome/Host:** `escola`
   - **Destino/Valor:** `<seu-usuario>.github.io`
6. Ative **Enforce HTTPS** quando o certificado emitir. O site ficará no ar em:
   `https://escola.perezarchitects.com.br/arquitetohibrido/`

### Opção B · Repositório exclusivo só deste curso
Se criar um repositório chamado `arquitetohibrido` dentro da conta conectada ao subdomínio `escola.*`, suba o **conteúdo de dentro** de `arquitetohibrido/` (`index.html`, `assets/`, `vsl-preview/`) junto com `.nojekyll` na raiz do repositório.

## 3 substituições manuais antes de rodar tráfego

1. **Link do checkout:** em `arquitetohibrido/index.html`, busque por `SUBSTITUIR href PELO LINK DO CHECKOUT` e cole a URL real da sua plataforma (Hotmart, Kiwify ou equivalente).
2. **Vídeo VSL oficial (quando gravar/renderizar):** no Hero de `arquitetohibrido/index.html`, busque por `SUBSTITUIR ESTE BLOCO PELO IFRAME/VIDEO DA VSL OFICIAL` e troque o placeholder 16:9 pelo player do Wistia, Vimeo, YouTube ou `<video>` MP4.
3. **Parcelamento e data real de virada:** confirme o texto `[CONFIRMAR PARCELA NA PLATAFORMA]` no card da Turma Fundadora (`R$ 697` / regular `R$ 997`).
