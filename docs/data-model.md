# Modelo de Dados — MVP

> Validado na Fase 1 (2026-08-14). Decisões-chave: organizadores são os únicos usuários com login; stats e rating nunca são persistidos; fut7 com formação fixa 1-2-3-1.
>
> Banco: PostgreSQL no Supabase (projetos separados para staging e prod). Schema da aplicação e migrations controlados via Prisma; Supabase entra como Postgres gerenciado + Auth com cadastro.

## Entidades

```
enum Position { GOLEIRO, ZAGUEIRO, ALA, MEIA, ATACANTE }
enum Team     { A, B }

User (organizadores — espelho do Supabase Auth)
  id          uuid  PK (= auth.users.id)
  name        text
  email       text  unique
  created_at  timestamptz

Player
  id                  uuid  PK
  name                text  NOT NULL
  nickname            text?
  photo_url           text?
  position_primary    Position  NOT NULL
  position_secondary  Position?          -- "quebra-galho"
  active              boolean  default true  -- desativar, nunca deletar
  user_id             uuid?  FK -> User  -- nullable; prepara V2 (login de jogadores)
  created_at          timestamptz

Match
  id          uuid  PK
  date        date  NOT NULL
  location    text?
  score_a     int   NOT NULL
  score_b     int   NOT NULL
  created_by  uuid  FK -> User
  created_at  timestamptz

MatchPlayer (participação em uma partida)
  id         uuid  PK
  match_id   uuid  FK -> Match
  player_id  uuid  FK -> Player
  team       Team  NOT NULL
  goals      int   default 0
  assists    int   default 0
  UNIQUE (match_id, player_id)
```

## Decisões e justificativas

- **`MatchResult` fundido em `Match`** — relação sempre 1:1; tabela separada só adicionava JOIN.
- **Stats/rating calculados on-the-fly** — nunca persistidos. Permite evoluir a fórmula sem migration nem backfill.
- **`active` em vez de delete** — jogador que sai da pelada mantém o histórico das partidas.
- **`position_played` por partida ficou fora do MVP** — gerador usa apenas as posições cadastradas.
- **Invariante de placar**: `score_x >= SUM(goals)` do time X (gol contra / autor desconhecido é permitido). Validado na aplicação.

## Gerador de times (especificação inicial)

Formação alvo por time (constante no MVP): **1 GOL, 2 ZAG, 2 ALA, 1 MEI, 1 ATA**.

1. Agrupar presentes por posição primária.
2. Para cada posição da formação, distribuir candidatos via **snake draft por rating** (A-B-B-A).
3. Slots sem candidato primário: cobrir com quem tem a posição como **secundária**.
4. Ainda faltando: alocar por melhor encaixe; excedentes (>14 presentes) distribuídos por rating.
5. Goleiros fixos: garantir 1 por time quando houver 2+.
6. Resultado é uma **sugestão** — organizador pode trocar jogadores manualmente antes de confirmar.

**Rating (fórmula inicial, ajustável):** combinação com pesos fixos de gols/jogo, assistências/jogo e aproveitamento. Casos de borda (cold start, poucos jogos) serão mapeados pelo QA na Fase 3.
