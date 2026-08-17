# 🥅 Projeto Pelada — Handoff para Sessão de Planejamento

> Documento gerado na sessão de brainstorming inicial.  
> Leve este arquivo para a próxima sessão e invoque os agentes abaixo.

---

## Contexto do Projeto

**Quem:** João Pedro e seus amigos têm uma pelada mensal, toda semana aos domingos.

**Como funciona hoje:**

- Confirmações no grupo de WhatsApp dos mensalistas
- Financeiro gerenciado em planilha por um organizador (cobra mensalistas, controla caixa, gerencia substitutos)
- Times divididos manualmente pelos organizadores, sem critério objetivo

**A principal dor:**

> Times desequilibrados estragam o futebol. A divisão é feita no olho, sem dados.

---

## Visão do Produto

Um app mobile onde os organizadores registram cada partida (gols, assistências, resultado por time) e o sistema usa esses dados para gerar times automaticamente balanceados nas próximas peladas.

**Tagline provisória:** _"Quem jogou melhor, joga no mesmo time que quem jogou pior."_

---

## MVP — Escopo Fechado

### ✅ Entra no MVP

| #   | Feature               | Descrição                                                         |
| --- | --------------------- | ----------------------------------------------------------------- |
| 1   | Cadastro de jogadores | Nome, foto opcional, posição                                      |
| 2   | Registro de partida   | Quem jogou, gols, assistências, resultado (time A x time B)       |
| 3   | Stats por jogador     | Gols, assistências, vitórias, derrotas, aproveitamento            |
| 4   | Gerador de times      | Algoritmo que divide os presentes em times equilibrados via stats |
| 5   | Ranking               | Tabela de classificação dos jogadores                             |

### ❌ Fora do MVP (V2+)

- Financeiro (mensalistas, caixa, substitutos)
- Confirmações de presença
- Notificações push
- Integração WhatsApp
- Perfis públicos / compartilhamento

---

## Stack Definida

| Camada  | Tecnologia                        | Justificativa                                 |
| ------- | --------------------------------- | --------------------------------------------- |
| Backend | NestJS + Prisma                   | João já conhece NestJS                        |
| Banco   | PostgreSQL (Supabase)             | Gerenciado, free tier, auth embutido          |
| Auth    | Supabase Auth                     | Google Login simples, sem implementar do zero |
| Mobile  | Expo (React Native) + TypeScript  | Testa no celular via Expo Go sem Xcode        |
| UI      | NativeWind + React Native Paper   | Tailwind no mobile + componentes prontos      |
| Estado  | Zustand                           | Simples, leve, ótimo para aprender            |
| Deploy  | Railway (backend) + Supabase (DB) | Free tiers, CI/CD fácil via GitHub            |

---

## Modelo de Dados — Rascunho Inicial

```
Player
  id, name, nickname, position, photo_url, created_at

Match
  id, date, location, created_at

MatchPlayer (participação de cada jogador em uma partida)
  id, match_id, player_id, team (A|B), goals, assists

MatchResult
  id, match_id, score_a, score_b
```

> ⚠️ O Tech Lead deve revisar e validar este modelo na primeira sessão.

---

## Agenda da Primeira Sessão com Agentes

### Fase 1 — PM + Tech Lead (planejamento)

- [ ] Validar e expandir o modelo de dados
- [ ] Escrever as user stories do MVP em formato padrão
- [ ] Definir a estrutura de pastas do monorepo
- [ ] Definir convenções: commits, branches, PR reviews
- [ ] Criar o README inicial do repositório

### Fase 2 — Dev (setup técnico)

- [ ] Inicializar o monorepo (NestJS + Expo)
- [ ] Configurar Supabase (projeto, banco, auth)
- [ ] Conectar Prisma ao banco
- [ ] Criar as primeiras migrations
- [ ] Setup do Expo com NativeWind

### Fase 3 — QA (revisão do setup)

- [ ] Revisar estrutura antes de começar a feature 1
- [ ] Validar se o modelo de dados suporta o MVP completo
- [ ] Mapear casos de borda do gerador de times

---

## Como Invocar os Agentes na Próxima Sessão

Cole isto no início da conversa com o Claude no Cowork:

```
Vamos iniciar a sessão de planejamento do projeto Pelada.
Leia o arquivo PELADA_HANDOFF.md para contexto completo.

Quero trabalhar com uma equipe de agentes:
- PM: define user stories, prioriza, questiona escopo
- Tech Lead: decide arquitetura, valida modelo de dados, define padrões
- Dev: implementa com explicações educativas
- QA: testa, pensa nos casos de borda, revisa

Comece convocando PM + Tech Lead para a Fase 1 da agenda.
Eu quero participar ativamente de cada decisão.
```

---

## Repositório GitHub

- **Nome sugerido:** `pelada-app`
- **Visibilidade:** Público (portfólio)
- **Estrutura inicial:**
  ```
  /apps
    /api        → NestJS
    /mobile     → Expo
  /packages
    /shared     → tipos e utilitários compartilhados
  README.md
  ```

---

## Perguntas em Aberto (para resolver na Fase 1)

1. O gerador de times: algoritmo simples (soma de pontos) ou algo mais sofisticado?
2. Como definir o "rating" de um jogador? Só stats ou tem pesos diferentes por posição?
3. Quem pode registrar uma partida? Só organizadores ou qualquer mensalista?
4. O app terá login para todos os jogadores ou só para os organizadores?

---

_Gerado em sessão de brainstorming — Claude Cowork_
