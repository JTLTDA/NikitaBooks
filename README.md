# NikitaBooks

Site estático (só HTML/CSS/imagens, sem build) para publicar histórias em quadrinhos
de graça — hoje com **A Criança do Rei · Capítulo 1 — O Gesto**.

## Estrutura

```
NikitaBooks/
├── index.html                        # página inicial / estante
├── 404.html
├── assets/
│   ├── css/style.css
│   ├── favicon.jpg
│   └── img/
│       ├── covers/a-crianca-do-rei.jpg
│       └── cap1/*.jpg                # quadros do capítulo (P&B otimizados)
└── obras/
    └── a-crianca-do-rei/
        ├── index.html                # ficha da obra + lista de capítulos
        └── capitulo-1.html           # leitor do mangá (imagens externas, ../../assets/...)
```

Todos os caminhos são **relativos** — o mesmo pacote funciona na raiz de um domínio,
no `*.pages.dev` da Cloudflare e no `usuario.github.io/NikitaBooks/` do GitHub Pages.

## Publicar — fluxo recomendado (grátis, 2 etapas)

### Etapa 1 — Código versionado no GitHub (fonte da verdade)
1. Crie um repositório **público** chamado `NikitaBooks` em https://github.com/new
2. Na pasta do projeto:
   ```bash
   git config user.name "SEU NOME"
   git config user.email "SEU-EMAIL-DO-GITHUB"
   git commit --amend --reset-author --no-edit   (o repositório já vem com um commit local inicial)
   git branch -M main
   git remote add origin https://github.com/SEU-USUARIO/NikitaBooks.git
   git push -u origin main
   ```
   *(Sem `gh` instalado, o push pede login no navegador na primeira vez.)*
   Alternativa com CLI: `winget install GitHub.cli` → `gh repo create NikitaBooks --public --source=. --remote=origin --push`

### Etapa 2 — Hospedar na Cloudflare Pages (onde já publica seus sites)
**Opção A — conectar o repo (automático para sempre):**
1. https://dash.cloudflare.com → **Workers & Pages → Create → Pages → Connect to Git**
2. Conecte a conta do GitHub e escolha o repo `NikitaBooks`
3. Build: **deixe vazio** (framework preset “None”) · Build command: *(vazio)* · Build output directory: `/`
4. Deploy → nasce o endereço `nikitabooks.pages.dev`. Cada `git push` republica sozinho.

**Opção B — upload direto (publica hoje, sem CLI):**
1. Compacte o **conteúdo** desta pasta em `NikitaBooks.zip` (o `index.html` na raiz do zip)
2. Cloudflare → **Workers & Pages → Create → Pages → Upload assets** → nome `nikitabooks` → envie o zip → Deploy

**Alternativa só-GitHub:** no repo, **Settings → Pages → Source: Deploy from branch `main`, pasta `/ (root)`**
→ site em `SEU-USUARIO.github.io/NikitaBooks/`. (A Cloudflare continua sendo o fluxo principal —
banda ilimitada e domínio próprio grátis depois, em Pages → Custom domains.)

## Atualizar (novo capítulo)
1. Gere o capítulo pelo pipeline de consistência (Bíblia → model sheets → i2i com refs → QA → P&B)
2. Copie as imagens para `assets/img/capN/`, crie `obras/<obra>/capitulo-N.html` apontando para elas
3. Adicione o capítulo na ficha da obra (`obras/<obra>/index.html`) e, se for obra nova, um card na home
4. `git add -A && git commit -m "Capítulo N" && git push` — a Cloudflare republica em ~1 min

## Testar local
```bash
python -m http.server 8000   # abra http://localhost:8000
```
