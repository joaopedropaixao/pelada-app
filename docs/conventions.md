# Convenções do Repositório

## Branches — Git Flow

- `main` → produção. Só recebe merge de `develop` (release) ou `hotfix/*`.
- `develop` → staging. Base de todo trabalho.
- `feature/<escopo>` → sai de `develop`, volta via PR (ex.: `feature/gerador-times`).
- `hotfix/<escopo>` → sai de `main`, volta para `main` e `develop`.

## Commits — Conventional Commits

`<tipo>(<escopo>): <descrição no imperativo>`

Tipos: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`.
Escopos: `api`, `mobile`, `shared`, `db`.

Exemplo: `feat(api): adicionar endpoint de geração de times`

## Pull Requests

- Toda feature entra em `develop` via PR.
- **Review pelo agente QA** antes do merge: revisão do diff + checklist de teste manual de interface gerado por feature.
- CI verde é pré-requisito de merge.

## Ambientes e Deploy

| Branch      | Ambiente | Backend               | Banco/Auth               | Mobile                        |
| ----------- | -------- | --------------------- | ------------------------ | ----------------------------- |
| `feature/*` | Local    | api local             | Supabase staging         | Expo Go                       |
| `develop`   | Staging  | Railway (api-staging) | Supabase projeto staging | EAS Update canal `preview`    |
| `main`      | Produção | Railway (api)         | Supabase projeto prod    | EAS Update canal `production` |

- Dois projetos Supabase separados (staging e prod) — migration errada nunca encosta em dados reais.
- Migrations sempre via Prisma (`prisma migrate dev` local, `prisma migrate deploy` no CI/CD) — o schema da aplicação é nosso, o Supabase é só o Postgres gerenciado.
- Deploys automáticos via GitHub (Railway) a cada merge na branch correspondente.
- Supabase também é usado pelo Lovable nas prototipações de tela.

## Autenticação

- **Supabase Auth** com cadastro público (sign-up por e-mail + Google Login).
- Tabela `User` da aplicação espelha `auth.users` via `id`.
- No MVP, todo usuário cadastrado é organizador; papéis diferenciados ficam para a V2.

## Estrutura do Monorepo

```
/apps
  /api        → NestJS + Prisma
  /mobile     → Expo (React Native) + TypeScript
/packages
  /shared     → tipos e utilitários compartilhados
/docs         → decisões, modelo de dados, user stories
README.md
```
