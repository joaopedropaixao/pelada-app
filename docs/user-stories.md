# User Stories — MVP

> Persona única do MVP: **Organizador** (único perfil com login).
> Jogadores são registros sem conta (login para todos fica na V2).

## US1 — Cadastro de jogadores

**Como** organizador, **quero** cadastrar jogadores com nome, apelido, foto e posições (primária + quebra-galho), **para** ter o elenco da pelada no app.

**Critérios de aceite**

- Nome e posição primária são obrigatórios
- Posição secundária ("quebra-galho") e foto são opcionais
- Posições possíveis: Goleiro, Zagueiro, Ala, Meia, Atacante (fut7)
- Jogador pode ser editado e desativado — nunca deletado (preserva histórico de partidas)

## US2 — Registro de partida

**Como** organizador, **quero** registrar uma partida com data, presentes por time, placar, gols e assistências, **para** alimentar as estatísticas.

**Critérios de aceite**

- Um jogador não pode estar nos dois times na mesma partida
- Placar de um time deve ser ≥ soma dos gols individuais do time (permite gol contra / autor desconhecido)
- Partida pode ser editada depois de salva
- Apenas organizadores registram partidas

## US3 — Stats por jogador

**Como** organizador, **quero** ver as estatísticas de cada jogador (jogos, gols, assistências, V/E/D, aproveitamento), **para** conhecer o desempenho de cada um.

**Critérios de aceite**

- Stats sempre calculadas a partir das partidas registradas — nunca digitadas ou persistidas
- Jogador sem partidas exibe stats zeradas, não erro

## US4 — Gerador de times

**Como** organizador, **quero** selecionar os presentes do dia e receber dois times balanceados por posição e rating, **para** acabar com a divisão no olho.

**Critérios de aceite**

- Respeita a formação alvo 1-2-3-1 (1 GOL, 2 ZAG, 2 ALA, 1 MEI, 1 ATA) quando possível
- Usa a posição secundária para cobrir slots sem candidato primário
- Permite trocas manuais entre os times antes de confirmar
- Funciona com número ímpar de presentes e com menos de 14 jogadores
- Goleiros são fixos: o gerador garante 1 por time quando houver 2+ goleiros presentes

## US5 — Ranking

**Como** organizador, **quero** ver a tabela de classificação dos jogadores, **para** dar um gostinho de competição à pelada.

**Critérios de aceite**

- Ordenável por rating, gols, assistências e aproveitamento
- Mínimo de jogos para entrar no ranking (evita 1 jogo / 1 vitória = 100%)

---

_Aprovadas por João em 2026-08-14 (Fase 1 de planejamento)._
