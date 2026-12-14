# Conexão Pais

> **Ajudando a unir famílias e gerações.**

Portal editorial e comunidade para famílias: artigos, colunas, revista digital em PDF, diretório de profissionais
parceiros e área da comunidade, para quem cuida, educa e acompanha crianças e adolescentes.

- **Site no ar:** https://conexaopais.com.br
- **App mobile:** [anasprenger/conexaopais.app](https://github.com/anasprenger/conexaopais.app), que usa o mesmo banco
  de dados e as mesmas contas deste site
- Projeto Integrador do curso Técnico em Informática para a Internet (Senac Santa Cruz), apresentado na feira de
  projetos de novembro de 2026

## Funcionalidades

- **Conteúdo:** artigos com categorias, colunas assinadas e revista digital com leitor de PDF página a página.
- **Contas e níveis:** cadastro de família ou profissional, login, recuperação de senha e exclusão da própria conta.
  Os níveis são `usuario`, `profissional` e `admin`.
- **Profissionais:** cadastro com profissão e registro, verificação pela administração (aprovar, recusar ou pedir
  ajustes) e perfil público com contato.
- **Comunidade:** curtir, salvar e comentar publicações; formulário de contato com limite de envios.
- **Publicação:** profissionais aprovados e a administração publicam, editam e removem artigos.
- **Administração:** verificação de profissionais, moderação de conteúdo e gestão de usuários.
- **E-mails:** modelos próprios para cadastro, recuperação de senha, convite e avisos.

## Tecnologias

| Camada | Tecnologia |
| --- | --- |
| Front-end | React, TypeScript, TanStack Start/Router (rotas por arquivo), Tailwind CSS, componentes Radix UI |
| Formulários | React Hook Form + Zod |
| Back-end e banco | Supabase (PostgreSQL, Auth, Storage), funções de servidor do TanStack Start |
| Segurança no banco | Políticas RLS e gatilhos (por exemplo, só admin altera a verificação profissional) |
| Revista | pdf.js (`pdfjs-dist`) |
| Desenvolvimento | Vite, ESLint, Prettier, Bun; projeto construído com apoio do [Lovable](https://lovable.dev) |

## Estrutura

```
conexaopais/
├── src/
│   ├── routes/          Páginas do site (cada arquivo é uma rota)
│   ├── components/      Componentes de interface
│   ├── integrations/    Cliente e autenticação do Supabase
│   ├── lib/             Regras de conteúdo, funções de servidor e modelos de e-mail
│   └── hooks/           Hooks de autenticação e layout
├── supabase/migrations/ Histórico da estrutura do banco (tabelas, políticas e funções)
├── drizzle/             Migrações de segurança do banco
├── public/              Arquivos públicos (revistas em PDF, robots.txt)
└── roadmap.md           Etapas concluídas e próximas
```

## Como executar

1. Instale o [Node.js](https://nodejs.org) e o [Bun](https://bun.sh).
2. Copie `.env.example` para `.env` e preencha com os dados do projeto no Supabase.
3. Na pasta do projeto:

```bash
bun install
bun run dev
```

O banco de dados, as contas, os comentários e os arquivos enviados ficam no Supabase e **não** fazem parte deste
repositório. O `.env` e a pasta `node_modules` também ficam de fora.

## Autoria

Desenvolvido por **Ana Elisa Sprenger** ([@anasprenger](https://github.com/anasprenger) ·
[LinkedIn](https://www.linkedin.com/in/anaelisasprenger)), como projeto em grupo do curso.
