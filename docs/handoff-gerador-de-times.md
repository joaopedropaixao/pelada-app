# Handoff Spec — Gerador de times

> Gerado com `design:design-handoff`.
> **Este arquivo é feito para ser colado inteiro** como prompt no Claude Code (com o plugin `frontend-design`) ou em qualquer ferramenta de prototipagem. Ele é autocontido: não depende de ler os outros docs.

## Como usar

```
Construa a tela abaixo como um componente Expo (React Native + TypeScript + NativeWind).
Use dados mockados — sem chamadas de API. Siga o spec literalmente.

[cole o conteúdo deste arquivo a partir de "Overview"]
```

Para prototipar outra tela, troque a seção "Overview" e "Layout" pelas da tela desejada em `design-brief.md` e mantenha os tokens.

---

## Overview

Tela central do app **FutMensal**. O organizador seleciona quem apareceu na pelada e recebe dois times balanceados por posição e rating, exibidos sobre um campo de fut7 visto de cima. Ele pode trocar jogadores manualmente antes de confirmar.

Contexto de uso: em pé, à beira do campo, uma mão só, à noite, possivelmente com pressa. Isso dita alvos de toque grandes, contraste alto e nenhuma ação destrutiva sem confirmação.

Plataforma: mobile apenas (Expo). Sem breakpoints de desktop.

## Design tokens

| Token | Valor | Uso |
|---|---|---|
| `surface-0` | `#0A100C` | Fundo da tela |
| `surface-1` | `#101A14` | Cards e painéis |
| `surface-2` | `#17241B` | Blocos dentro de card (StatTile) |
| `border` | `#223329` | Divisórias e botões outline |
| `text-primary` | `#E4EDE7` | Nomes, números |
| `text-secondary` | `#93A79B` | Labels, posições |
| `text-muted` | `#64756A` | Slots vazios, dicas |
| `brand-action` | `#FFB020` | Botão primário, seleção, destaque numérico |
| `brand-action-bg` | `#3A2A08` | Fundo de chips ativos |
| `brand-action-ink` | `#241500` | Texto sobre `brand-action` |
| `pitch` | `#1E4231` | Campo |
| `pitch-line` | `rgba(255,255,255,0.18)` | Linhas do campo |
| `pitch-zone-top` | `rgba(255,255,255,0.045)` | Território do time B |
| `pitch-zone-bottom` | `rgba(0,0,0,0.14)` | Território do time A |
| `team-a` | `#14171C` (config.) | Anel do time A |
| `team-b` | `#F5F7FA` (config.) | Anel do time B |
| `danger` | `#E4614C` | Avisos de validação |
| `radius-control` | `8px` | Botões, chips |
| `radius-card` | `12px` | Cards, campo |
| `space` | `4 · 8 · 12 · 16 · 24 · 32` | Escala base 4 |

Tipografia: Inter, pesos 400 e 600. Escala 28 / 20 / 15 / 13 / 11.
**Todo número usa `font-variant-numeric: tabular-nums`.**

## Layout

Coluna única, três blocos empilhados:

1. **Cabeçalho** (altura fixa) — data da pelada à esquerda, contador de presentes à direita como chip.
2. **Campo** (flex, ocupa o espaço disponível) — proporção 3:4, `radius-card`, margem lateral de 16.
3. **Rodapé** (altura fixa, seguro contra a home bar) — `TeamBalanceBar` + botões.

Ao selecionar um jogador, um painel sobe de baixo (bottom sheet) cobrindo ~45% da altura, com o perfil e a lista de trocas. O campo permanece visível acima.

### Posicionamento no campo

Formação 1-2-3-1 por time. Coordenadas em porcentagem do container:

| Slot | Time A (baixo) | Time B (cima) |
|---|---|---|
| Goleiro | `50%, 88%` | `50%, 12%` |
| Zagueiro 1 | `30%, 76%` | `30%, 24%` |
| Zagueiro 2 | `70%, 76%` | `70%, 24%` |
| Ala 1 | `16%, 63%` | `16%, 37%` |
| Meia | `50%, 63%` | `50%, 37%` |
| Ala 2 | `84%, 63%` | `84%, 37%` |
| Atacante | `50%, 53%` | `50%, 47%` |

**Time A é sempre a metade de baixo.** Nunca inverter entre telas.

## Componentes

| Componente | Props | Notas |
|---|---|---|
| `TeamToken` | `teamColor`, `size`, `photoUrl?`, `selected`, `emptySlot` | Foto no círculo, cor do time no anel de 3px, halo de 1px em `surface-0` entre os dois |
| `PitchView` | `teamA`, `teamB`, `selectedId?`, `onSelect` | Campo + 14 slots posicionados |
| `TeamBalanceBar` | `ratingA`, `ratingB` | Rating de cada time e a diferença ao centro |
| `PlayerCard` | `player` | Avatar, nome, badges de posição, 4 `StatTile` |
| `SwapList` | `candidates`, `onSwap` | Candidatos do time oposto para troca |
| `PositionBadge` | `position`, `variant` | Primária = fundo `brand-action-bg`; secundária = outline `border` |

Tamanhos do `TeamToken`: `sm` 22px (listas), `md` 34px (campo), `lg` 44px (perfil). Alvo de toque sempre ≥ 44px, mesmo quando o círculo é menor.

## Estados e interações

| Elemento | Estado | Comportamento |
|---|---|---|
| `TeamToken` | Padrão | Foto + halo + anel do time |
| `TeamToken` | Selecionado | Anel externo de 3px em `brand-action`; bottom sheet sobe |
| `TeamToken` | Slot vazio | Círculo tracejado `text-muted`, sem preenchimento; toque abre "adicionar jogador" |
| `TeamToken` | Arrastando | Opacidade 0.6, escala 1.05 |
| Troca | Confirmada | Os dois tokens fazem cross-fade nas novas posições; `TeamBalanceBar` anima o número |
| `Sortear de novo` | Toque | Regera os times; se houver trocas manuais, pede confirmação antes de descartá-las |
| `Confirmar` | Toque | Salva a escalação e navega para o registro da partida |
| `Confirmar` | Carregando | Spinner no botão, botão desabilitado, campo não interativo |

**Seleção e troca:** primeiro toque seleciona; toque num jogador do time oposto executa a troca direta; toque no mesmo jogador desmarca. Arrastar um token sobre outro também troca — os dois caminhos coexistem porque arrastar é mais rápido e tocar é mais preciso.

## Casos de borda

- **Menos de 14 presentes** — slots vazios ficam visíveis e tracejados. A `TeamBalanceBar` mostra "time incompleto" em vez da diferença. Confirmar continua permitido: pelada com 11 é pelada.
- **Número ímpar de presentes** — o time com um jogador a menos recebe o slot vazio na posição de menor impacto (atacante). Aviso discreto: "time A joga com um a menos".
- **Nenhum goleiro presente** — os slots de goleiro ficam tracejados com o rótulo "sem goleiro". Não bloquear.
- **Mais de 14 presentes** — os excedentes aparecem numa faixa "fora" abaixo do campo, tocáveis para entrar no lugar de alguém.
- **Jogador sem foto** — iniciais sobre `surface-2`, mais um badge de 12px no canto inferior com a inicial do time.
- **Nome longo** — truncar com reticências em 10 caracteres sob o token; nome completo no bottom sheet.
- **Nenhum presente selecionado** — estado vazio: campo desenhado sem tokens e uma linha centralizada "selecione quem veio hoje".
- **Todos com zero partidas (cold start)** — o rating não diferencia ninguém. Mostrar aviso: "poucos dados ainda — os times estão divididos só por posição". É o caso mais provável nas primeiras semanas e precisa parecer intencional, não quebrado.

## Movimento

| Elemento | Gatilho | Animação | Duração | Easing |
|---|---|---|---|---|
| Bottom sheet | Seleção | Sobe de baixo | 240ms | `ease-out` |
| `TeamToken` | Troca | Move para a nova posição | 300ms | `ease-in-out` |
| `TeamBalanceBar` | Troca | Contagem numérica até o novo valor | 300ms | `linear` |
| Botão | Toque | Escala 0.98 | 100ms | `ease-out` |

Respeitar `prefers-reduced-motion`: substituir movimento por cross-fade de 150ms.

## Acessibilidade

- `accessibilityLabel` do token: `"<nome>, time <nome do time>, <posição>, rating <valor>"`.
- **Nunca depender só de cor** para identificar o time — o nome do time aparece em texto no bottom sheet e no rótulo acessível.
- Alvo de toque mínimo 44×44, inclusive nos tokens `sm`.
- Ordem de foco: cabeçalho → tokens do time A (goleiro → atacante) → tokens do time B → `TeamBalanceBar` → botões.
- Contraste verificado: `brand-action` sobre `surface-0` passa AA; anel de cada time passa 3:1 contra `pitch` (validado no seletor de cores).
- A `TeamBalanceBar` anuncia a mudança via live region após cada troca.

## Dados mockados sugeridos

14 jogadores com nomes brasileiros curtos, ratings entre 6.2 e 8.6, distribuição de posições: 2 goleiros, 4 zagueiros, 4 alas, 2 meias, 2 atacantes. Metade sem foto, para exercitar o estado de iniciais.
