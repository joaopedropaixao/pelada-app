# Design Brief — Pelada App

> Insumo para o plugin `frontend-design` do Claude Code.
> Direção aprovada na Fase 1.5 (2026-08-14): base **"Cartão de craque"** (jogador como card) com **campo de jogo como interface central**.
> Revisto em 2026-08-14 para **tema escuro** e **times preto e branco** (os coletes reais da pelada).

## Marca

**Nome: FutMensal** — vem de "mensalista", como o grupo se chama.

**Símbolo: o losango.** Sete nós ligados a um pivô central — a formação vista de cima, com as linhas de ligação entre os jogadores. As linhas são o elemento essencial: sem elas são pontos soltos; com elas, vira diagrama tático, que é o que o app faz.

Assinatura: símbolo à esquerda + `Fut` em `--text-primary` e `Mensal` em `--brand-action`.

Arquivos: `assets/icon-mark.svg` (usa `currentColor`, para uso in-app) e `assets/icon-app.svg` (512px com fundo, para as lojas).

Regras de uso:

- Espessura das linhas e raio dos nós são fixos no viewBox 48 — nunca redesenhar para tamanhos menores, apenas escalar.
- Tamanho mínimo: 17px. Abaixo disso as linhas fecham e o símbolo vira mancha.
- Sobre fundo colorido, usar a versão monocromática (`currentColor`) em `--text-primary`.
- Nunca aplicar o símbolo em cor de time — ele pertence ao app, não a um lado.

## Conceito

**Identidade: "Refletor"** — carvão esverdeado com âmbar de placar eletrônico. Jogo noturno visto da arquibancada.

O app é um **elenco vivo**. Cada jogador é um card com foto, posições e números — como figurinha de álbum. A tela-estrela não é o ranking: é o **campo**, onde os times gerados aparecem posicionados na formação real de fut7 (1-2-3-1), e cada jogador em campo é tocável para ver seu perfil e trocá-lo de time.

Diferencial a comunicar visualmente: **balanceamento por posição com dados reais**. O usuário precisa *ver* que o time está equilibrado — daí o placar de rating por time e a diferença exibidos abaixo do campo.

### Princípio que rege a paleta

> **A marca é o ambiente, não os times.**

As cores dos times são **configuráveis pelo usuário**, então nunca podem carregar a identidade do app. O shell (fundo, cards, botões, tipografia) forma um "estádio" constante e neutro; os times entram por cima como objetos estrangeiros, via anel colorido no `TeamToken`.

Consequências práticas:

- O shell é **monocromático verde** — do quase-preto `--surface-0` até `--pitch`, tudo na mesma família. O campo não é uma exceção cromática, é o membro mais claro da escala.
- O âmbar `--brand-action` é a única cor fora dessa família, e é reservado a ações, seleção e destaque numérico. Nunca aparece como cor de time (validado na tela de configuração).
- As **superfícies se distinguem por luminosidade, não por borda**: `--surface-0` → `--surface-1` → `--surface-2` são três degraus perceptíveis. Nenhum card tem a mesma cor do fundo da tela.
- Territórios de time no campo saem de **camadas de preto e branco sobre o verde**, não de cores novas — assim funcionam com qualquer par de cores configurado.

> **Histórico:** a primeira versão usava carvão acromático (`#0F1113`). Na prática, isso fez o verde do campo virar a única cor da tela e parecer uma imagem colada num app preto. Corrigido na rodada 2 do protótipo.

## Tokens

### Cores — tema escuro (padrão do app)

```
--surface-0         #0A100C   fundo de página (carvão esverdeado)
--surface-1         #101A14   card
--surface-2         #17241B   bloco dentro de card (StatTile)
--border            #223329

--text-primary      #E4EDE7
--text-secondary    #93A79B
--text-muted        #64756A

--brand-action      #FFB020   ÚNICA cor de marca — botões, links, seleção, destaque numérico
--brand-action-bg   #3A2A08   fundo de chips e badges de marca
--brand-action-ink  #241500   texto sobre --brand-action

--pitch             #1E4231   campo — o membro mais claro da família verde
--pitch-line        rgba(255,255,255,0.18)
--pitch-zone-top    rgba(255,255,255,0.045)   território do time B
--pitch-zone-bottom rgba(0,0,0,0.14)          território do time A

--team-a            configurável   padrão #14171C (preto)
--team-b            configurável   padrão #F5F7FA (branco)

--success           #3BAE7A   vitória
--danger            #E4614C   derrota
--neutral           #8A93A8   empate
```

**Decisão central:** as cores de time são dados do usuário, não decisão de marca. Isso liberou a paleta para ter **uma única cor de marca** (`--brand-action`), usada exclusivamente em ações, seleção e destaque numérico. Se um elemento não é clicável, não está selecionado e não é um número herói, ele não usa âmbar.

Tema claro: fora do MVP. Nenhuma cor hardcoded — tokens desde o primeiro componente.

### Tipografia

- Família: **Inter** (ou a system font do RN). Pesos 400 e 600 apenas.
- **Números sempre com `font-variant-numeric: tabular-nums`** — crítico: sem isso, as colunas do ranking desalinham e a tela parece amadora.
- Escala: 28 (número herói) · 20 (título de tela) · 15 (corpo) · 13 (label) · 11 (badge/caption).
- Sentence case em todo lugar. Nada de caixa alta.

### Espaçamento e forma

- Base 4px: 4 · 8 · 12 · 16 · 24 · 32
- Raio: 8px em controles, 12px em cards, 50% em avatares
- Bordas de 0.5–1px em `--border`. Sem sombras, sem gradientes.
- Avatar de jogador: 44px no perfil, 34px em campo, 22px em listas.

## Componentes-base

| Componente | Descrição |
|---|---|
| `TeamToken` | Foto do jogador com anel na cor do time — ver spec dedicada abaixo |
| `PlayerAvatar` | Círculo com foto ou iniciais; usado fora do contexto de time (elenco, ranking) |
| `PositionBadge` | Chip 11px. Primária = fundo `--brand-action-bg`; secundária = outline `--border` |
| `StatTile` | Bloco compacto: label 11px em cima, número 17px embaixo. Usado em grid de 4 |
| `PlayerCard` | Avatar + nome + badges de posição + grid de 4 `StatTile` |
| `PitchView` | Campo vertical com 14 slots posicionais; jogador tocável; toque seleciona, segundo toque troca |
| `TeamBalanceBar` | Rating do time A · diferença · rating do time B, abaixo do campo |
| `TeamColorPicker` | Seletor das duas cores da pelada, com validação de contraste (ver spec) |

## Componente novo: `TeamToken`

> Gerado com `design:design-system extend`.

### Problema

Precisamos identificar a que time um jogador pertence sem esconder quem ele é. As cores dos coletes **variam por grupo** (preto/branco no nosso caso, mas configurável), então o componente não pode assumir cor nenhuma — e ainda assim tem que ser legível sobre o campo verde e sobre `--surface-1`.

### Padrões existentes e por que não bastam

| Componente | O que compartilha | O que falta |
|---|---|---|
| `PlayerAvatar` | Círculo, foto, iniciais | Não carrega identidade de time nem garante contraste contra o campo |

### Design proposto

**A foto do jogador ocupa o círculo inteiro; a cor do time é um anel ao redor.** O jogador continua sendo o protagonista e o time vira contexto — que é a hierarquia correta.

| Propriedade | Tipo | Padrão | Descrição |
|---|---|---|---|
| `teamColor` | `string` | — | Hex vindo das configurações da pelada |
| `size` | `'sm' \| 'md' \| 'lg'` | `'md'` | 22 / 34 / 44 px |
| `photoUrl` | `string?` | — | Foto; sem ela, iniciais sobre `--surface-2` |
| `selected` | `boolean` | `false` | Anel de 3px em `--brand-action` por fora do anel do time |
| `emptySlot` | `boolean` | `false` | Slot vazio no campo — círculo tracejado, sem preenchimento |

Espessura do anel: 2px em `sm`, 3px em `md` e `lg`.

**Halo de separação:** entre a foto e o anel do time vai 1px de `--surface-0`. Sem isso, uma foto escura encosta num anel escuro e o anel some. É o detalhe que faz o componente funcionar com qualquer cor configurada.

| Estado | Visual |
|---|---|
| Default | foto + halo 1px + anel na cor do time |
| Selecionado | anel externo 3px `--brand-action` |
| Arrastando | opacidade 0.6, escala 1.05 |
| Slot vazio | borda tracejada `--text-muted`, sem preenchimento |

### Acessibilidade

- **Nunca depender só de cor.** O nome do time acompanha o token em texto sempre que houver espaço, e o `accessibilityLabel` é `"<nome do jogador>, time <nome do time>"`.
- Alvo de toque mínimo de 44px, mesmo quando o círculo visual é menor.
- Quando o jogador **não tem foto**, a inicial do time aparece num badge de 12px no canto inferior — usa espaço que já estaria vazio e resolve daltonismo sem custo visual.

### Tela de configuração — cores da pelada

Duas cores definidas uma vez por grupo, valendo para todas as partidas.

Validações obrigatórias no seletor:

1. **Contraste entre os dois times ≥ 3:1** — impede escolher dois tons parecidos.
2. **Cada cor ≥ 3:1 contra `--pitch`** — impede um time invisível em campo.
3. **Bloquear proximidade com `--brand-action`** — se a cor escolhida ficar perto do âmbar, o time se confunde com botões e números.

Falha em qualquer regra: aviso inline explicando *qual* problema ocorreu ("essas duas cores ficam parecidas demais em campo"), com sugestão do tom mais próximo que passa.

Oferecer duplas prontas já validadas como atalho: preto/branco, azul/vermelho, laranja/verde-água, roxo/amarelo.

### Variantes avaliadas

| Variante | Prós | Contras |
|---|---|---|
| **Foto + anel de time** ✅ escolhida | Jogador em primeiro plano, funciona com qualquer cor configurada | Exige o halo de 1px para não falhar em cores escuras |
| Círculo preenchido com a cor do time | Máxima legibilidade do time | Elimina a foto — mata o conceito de "figurinha" |
| Barra na base do círculo | Preserva a foto inteira | Menos óbvia à distância, some em tamanho `sm` |

### Questões em aberto

- Em partidas históricas, o token reflete a cor do colete daquele dia ou a configuração atual? (Sugestão: guardar as cores no registro da partida.)
- Vale permitir um nome para cada time ("time preto" vs. "os Cascudos")?

## Telas do MVP

### 1. Login / cadastro
Fundo `--surface-0`, logo centralizada, campos de e-mail e senha, botão primário em `--brand-action` e "Entrar com Google" como botão secundário outline. Link de cadastro abaixo. Sem ilustração pesada — a tela deve carregar rápido e sair do caminho.

### 2. Elenco (lista de jogadores)
Lista de `PlayerCard` compactos, com busca no topo e filtro por posição em chips horizontais. FAB em `--brand-action` para adicionar jogador. Jogador desativado aparece com opacidade reduzida no fim da lista.

**Cadastro de jogador**: foto (opcional, com placeholder de iniciais), nome, apelido, seletor visual de posição primária e secundária — o seletor deve ser um **mini-campo com as 5 posições tocáveis**, não um dropdown. É a interação mais divertida do app e reforça o conceito.

### 3. Registro de partida
Fluxo em etapas, uma decisão por tela: (a) data e local, (b) quem jogou e em que time — reaproveita a `PitchView`, (c) placar, (d) gols e assistências por jogador com steppers `−  0  +`.

Validação visível: se a soma dos gols individuais passar do placar do time, mostrar aviso inline em `--danger` sem bloquear a navegação para trás.

### 4. Gerador de times ⭐
A tela mais importante. Seleção dos presentes (chips), depois `PitchView` com os dois times na formação 1-2-3-1 — **time A sempre na metade de baixo, time B em cima**, em todas as telas. Abaixo, `TeamBalanceBar`.

Tocar num jogador abre o `PlayerCard` dele e a lista "trocar com" (candidatos do outro time, ordenados por proximidade de rating e compatibilidade de posição). Botões: `Sortear de novo` (outline) e `Confirmar` (preenchido em `--brand-action`).

Estados de borda a desenhar: menos de 14 presentes (slots vazios visíveis no campo), número ímpar, e nenhum goleiro presente.

### 6. Configurações da pelada

Nome do grupo, formação padrão e o `TeamColorPicker` com as duas cores dos coletes. Preview ao vivo: dois `TeamToken` sobre um recorte de campo, para o organizador ver o resultado real antes de salvar. Duplas prontas como atalho acima do seletor livre.

### 5. Ranking
Tabela ordenável com cabeçalho de colunas tocável. Top 3 com destaque sutil (fundo `--brand-action-bg`), não com pódio ilustrado. Números em tabular-nums. Jogadores abaixo do mínimo de jogos aparecem numa seção separada "ainda sem ranking", com o número de jogos faltantes.

## Não fazer

- Emojis como ícones — usar uma biblioteca de ícones outline consistente
- Pódio 3D, brilhos, gradientes, confete
- Caixa alta em labels
- Números sem tabular-nums
- Ranking como tela inicial — o app abre no campo/gerador

## Referências consultadas

- [Partida](https://www.partida.app/) — o mais próximo do nosso MVP em escopo
- [FutBora](https://futbora.com.br/comparativo-apps-futebol-amador) — teto de features, útil para roadmap V2+
- [Chega+](https://www.chegamais.app/) — contraponto: balanceia por avaliação entre jogadores, não por stats
