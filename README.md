# ACERVO.G40 — Public Knowledge Repository

> Um servidor privado tornado público. Arquivo pessoal de logs, conhecimento, projetos, ferramentas e referências.

Estética: preto puro `#000`, vermelho `#FF0000`, mono, brutalista, terminal. Inspirado em fóruns underground, mas limpo como arquivo pessoal.

---

## Como abrir localmente (você baixou o ZIP)

### 1. Requisitos

- **Node.js 18+** instalado -> https://nodejs.org
- **PostgreSQL** rodando localmente. Você tem 3 opções:
  - **Opção mais fácil (recomendada): Docker**
  - Opção B: Postgres instalado na máquina
  - Opção C: Postgres na nuvem (Neon / Supabase grátis)

### 2. Descompactar e instalar

```bash
# entre na pasta que você descompactou
cd acervo-g40

# instale as dependências
npm install
```

### 3. Subir o banco de dados

#### Opção A — Docker (recomendada, 1 comando)

Instale o Docker Desktop (https://www.docker.com/products/docker-desktop)

Depois, na pasta do projeto:

```bash
docker-compose up -d
```

Pronto. Já vai criar um Postgres em `localhost:5432` com usuário `postgres` senha `postgres` e banco `app_db`.

> Tem um arquivo `docker-compose.yml` já pronto no projeto.

#### Opção B — Postgres local já instalado

Se já tem Postgres:

```bash
createdb app_db
# ou via psql: CREATE DATABASE app_db;
```

#### Opção C — Postgres na nuvem (se não quer instalar nada)

1. Crie conta grátis em https://neon.tech ou https://supabase.com
2. Crie um projeto e copie a `DATABASE_URL`
3. Cole no `.env`

### 4. Configurar o .env

Crie um arquivo `.env` na raiz (ou edite o existente):

```
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:5432/app_db
```

Se usou Neon/Supabase, cole a URL deles aqui.

### 5. Criar as tabelas

```bash
npx drizzle-kit push
```

Responda `yes` se pedir confirmação.

### 6. (Opcional) Popular com dados de exemplo

```bash
psql postgresql://postgres:postgres@127.0.0.1:5432/app_db -c "
INSERT INTO entries (title, body, section, is_public, tags, link) VALUES
('boot log — nova instância do acervo', 'Inicializei o ACERVO.G40 hoje. Objetivo: documentar tudo que passa pela minha máquina.', 'logs', true, 'meta, boot', NULL),
('fundamentos de redes TCP/IP', 'Anotações sobre o modelo TCP/IP: camadas, handshake de 3 vias, diferença TCP vs UDP.', 'knowledge', true, 'redes, tcp-ip', NULL),
('acervo.g40 — este site', 'Next.js + PostgreSQL + Drizzle. Estética terminal brutalista preto/vermelho.', 'projects', true, 'nextjs, web', NULL),
('neovim', 'Editor principal. Configurado com LSP e telescope.', 'tools', true, 'editor, dev', 'https://neovim.io'),
('arch wiki', 'A melhor documentação de Linux.', 'references', true, 'linux, docs', 'https://wiki.archlinux.org');
"
```

### 7. Rodar o site

```bash
npm run dev
```

Abra no navegador:

```
http://localhost:3000
```

### 8. Acessar o painel admin

- Vá em `http://localhost:3000/painel`
- Clique em `[ROOT]`
- Senha: `acervo2024`

Lá você pode criar/editar/deletar registros, marcar como público/privado, escolher seção (/LOGS, /KNOWLEDGE...).

---

## Versão HTML pura (abre com dois cliques)

O site tem um exportador que gera uma cópia **100% estática** — HTML + CSS puros,
sem Node, sem banco, sem servidor. O visual é idêntico porque reaproveita o CSS
compilado pelo próprio build.

```bash
npm run build
node scripts/export-static.mjs
```

Saída em `public/html/`:

```
index.html            home (boot + diretórios + feed)
logs/index.html       /LOGS
knowledge/index.html  /KNOWLEDGE
projects/index.html   /PROJECTS
tools/index.html      /TOOLS
references/index.html /REFERENCES
about/index.html      /ABOUT
404.html · root.html
style.css             todo o visual
entries.json          dados crus
```

Abra `public/html/index.html` com dois cliques. Funciona offline.

Já existe um pacote pronto em `public/acervo-g40-html.zip` (27KB).

**Publicar de graça:** arraste a pasta `public/html` em
[app.netlify.com/drop](https://app.netlify.com/drop), ou suba num repo e ative
GitHub Pages. Também funciona em Vercel, Cloudflare Pages e Neocities.

**O que muda na versão estática:** o painel `/painel` não existe (precisa de banco).
Para editar, abra os `.html` num editor de texto ou regenere pelo script.

## Estrutura do projeto

```
src/
├── app/
│   ├── layout.tsx       -> header ACERVO.G40, status bar, footer
│   ├── page.tsx         -> / homepage com boot + diretórios
│   ├── [section]/page.tsx -> /LOGS /KNOWLEDGE /PROJECTS /TOOLS /REFERENCES /ABOUT
│   ├── painel/page.tsx  -> /painel admin privado
│   └── api/entries/     -> API REST (GET/POST/PUT/DELETE)
├── db/schema.ts         -> tabela entries (title, body, section, isPublic, tags, link)
├── lib/sections.ts      -> definição das seções
└── app/globals.css      -> TODO o visual preto/vermelho terminal
```

## Seções

- `/LOGS` 0x01 — Registros e anotações
- `/KNOWLEDGE` 0x02 — Base de conhecimento
- `/PROJECTS` 0x03 — Projetos
- `/TOOLS` 0x04 — Ferramentas (com link externo)
- `/REFERENCES` 0x05 — Referências
- `/ABOUT` 0x00 — Manifesto

## Comandos úteis

```bash
npm run dev     # roda em desenvolvimento
npm run build   # build de produção
npm start       # inicia produção após build
npx drizzle-kit push  # aplica schema no banco
npx drizzle-kit studio # abre Drizzle Studio pra ver o banco
```

## Dúvidas

Se o site abrir mas sem registros, é normal — é porque o banco está vazio. Crie pelo /painel.

Se der erro de conexão com Postgres, verifique se o `DATABASE_URL` está certo e se o banco está rodando (`docker ps` ou `pg_isready`).

---

Feito como um bunker digital. _ blinking.
