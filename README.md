# ⚽ FutMensal

App mobile para organizar a pelada de domingo: registro de partidas, estatísticas por jogador e **geração automática de times balanceados** por posição e desempenho.

> _"Quem jogou melhor, joga no mesmo time que quem jogou pior."_

## O problema

Times divididos no olho estragam o futebol. O app registra cada partida (gols, assistências, resultado) e usa os dados para montar times equilibrados — fut7, formação 1-2-3-1, com goleiros fixos.

## MVP

1. **Cadastro de jogadores** — nome, foto, posição primária + quebra-galho
2. **Registro de partida** — presentes por time, placar, gols, assistências
3. **Stats por jogador** — gols, assistências, V/E/D, aproveitamento (sempre calculadas, nunca digitadas)
4. **Gerador de times** — snake draft por posição + rating, com ajuste manual
5. **Ranking** — classificação dos jogadores

Fora do MVP (V2+): financeiro, confirmações de presença, notificações, login para jogadores.

## Stack

| Camada | Tecnologia |
|---|---|
| Backend | NestJS + Prisma |
| Banco | PostgreSQL gerenciado (Supabase — projetos staging e prod) |
| Auth | Supabase Auth (cadastro por e-mail + Google Login) |
| Mobile | Expo (React Native) + TypeScript |
| UI | NativeWind + React Native Paper |
| Estado | Zustand |
| Deploy | Railway (api, staging/prod) + Supabase (2 projetos) + EAS Update |

## Estrutura

```
/apps
  /api        → NestJS + Prisma
  /mobile     → Expo + TypeScript
/packages
  /shared     → tipos e utilitários compartilhados
/docs         → decisões de produto e arquitetura
```

## Documentação

- [Design brief (marca, direção visual e telas)](docs/design-brief.md)
- [Handoff spec — gerador de times](docs/handoff-gerador-de-times.md)
- [Prompts para o Claude Design](docs/prompt-claude-design.md)
- [User stories do MVP](docs/user-stories.md)
- [Modelo de dados + spec do gerador](docs/data-model.md)
- [Convenções (Git Flow, commits, PRs, ambientes)](docs/conventions.md)

## Fluxo de trabalho

Git Flow: `feature/*` → `develop` (staging) → `main` (produção). Conventional Commits. PRs revisados antes do merge. Detalhes em [docs/conventions.md](docs/conventions.md).

---

_Projeto pessoal de João Pedro Paixão — construído com uma equipe de agentes (PM, Tech Lead, Dev, QA) no Claude Cowork._
