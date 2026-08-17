# Prompts para o Claude Design

> Briefings prontos para colar no [Claude Design](https://claude.com/product/design).
> Diferente do `handoff-gerador-de-times.md` (linguagem de engenharia, para implementar), este é um **PRD de prototipação**: problema, persona, user stories com critérios de aceite, inventário de telas, identidade e casos de borda.

---

## 1 · Prompt inicial — PRD completo (cole isto primeiro)

```
Preciso desenhar o FutMensal, um app mobile para organizar a pelada semanal
de fut7 de um grupo de amigos. Abaixo vai o PRD completo. Leia inteiro antes
de começar e, ao final, gere a tela indicada na seção 10.

────────────────────────────────────────
1. PROBLEMA
────────────────────────────────────────
Um grupo de ~20 amigos joga fut7 todo domingo. Hoje os organizadores dividem
os times no olho, sem critério objetivo, e o resultado é recorrente: um time
muito mais forte que o outro, jogo desequilibrado, e a tarde estragada.
Ninguém registra nada, então não existe memória de quem joga bem ou mal.

Métrica de sucesso do produto: o organizador parar de dividir times na mão.
Se ele continuar refazendo os times manualmente depois do sorteio, o produto
falhou.

────────────────────────────────────────
2. USUÁRIO E CENÁRIO DE USO
────────────────────────────────────────
Persona única do MVP: o ORGANIZADOR. São 2 ou 3 pessoas no grupo. Só eles
têm conta no app. Os demais jogadores são registros sem login — aparecem no
app, mas não o usam. (Login para todos os jogadores é V2.)

Dois momentos de uso, bem diferentes entre si:

a) ANTES DO JOGO — em pé, à beira do campo, uma mão só, à noite, com pressa,
   gente esperando. Precisa ser rápido e ter alvos de toque grandes.
b) DEPOIS DO JOGO — sentado, sem pressa, registrando o que aconteceu.
   Aqui pode haver mais campos e mais etapas.

O design deve refletir essa diferença: o gerador é enxuto e direto; o
registro de partida pode ser um fluxo mais longo.

────────────────────────────────────────
3. ESCOPO
────────────────────────────────────────
Dentro do MVP: cadastro de jogadores, registro de partida, estatísticas por
jogador, gerador de times, ranking, configurações da pelada.

Fora do MVP (não desenhar): financeiro e mensalidades, confirmação de
presença, notificações push, integração com WhatsApp, perfis públicos,
compartilhamento social.

────────────────────────────────────────
4. USER STORIES
────────────────────────────────────────

US1 — CADASTRO DE JOGADORES
Como organizador, quero cadastrar jogadores com nome, apelido, foto e
posições, para ter o elenco da pelada no app.
- Nome e posição primária são obrigatórios
- Posição secundária ("quebra-galho") e foto são opcionais
- Posições possíveis: goleiro, zagueiro, ala, meia, atacante
- Jogador pode ser editado e desativado, nunca deletado (preserva histórico)
- O seletor de posição NÃO é um dropdown: é um mini-campo de fut7 com as
  cinco posições tocáveis. É a interação mais característica do app

US2 — REGISTRO DE PARTIDA
Como organizador, quero registrar uma partida com data, presentes por time,
placar, gols e assistências, para alimentar as estatísticas.
- Um jogador não pode estar nos dois times na mesma partida
- O placar de um time deve ser maior ou igual à soma dos gols individuais
  (permite gol contra e autor desconhecido)
- Partida pode ser editada depois de salva
- Fluxo em etapas, uma decisão por tela

US3 — ESTATÍSTICAS POR JOGADOR
Como organizador, quero ver jogos, gols, assistências, vitórias, empates,
derrotas e aproveitamento de cada jogador, para conhecer o desempenho.
- Sempre calculadas das partidas, nunca digitadas
- Jogador sem partidas exibe tudo zerado, não erro

US4 — GERADOR DE TIMES  ← esta é a tela-estrela
Como organizador, quero selecionar os presentes e receber dois times
balanceados por posição e rating, para acabar com a divisão no olho.
- Respeita a formação 1-2-3-1 quando possível
- Usa a posição secundária para cobrir posições sem candidato
- Permite trocas manuais antes de confirmar
- Funciona com número ímpar de presentes e com menos de 14
- Goleiros são fixos: garante 1 por time quando houver 2 ou mais

US5 — RANKING
Como organizador, quero ver a classificação dos jogadores, para dar um
gostinho de competição à pelada.
- Ordenável por rating, gols, assistências e aproveitamento
- Mínimo de jogos para entrar no ranking (evita 1 jogo, 1 vitória, 100%)

US6 — CONFIGURAÇÕES DA PELADA
Como organizador, quero definir as cores dos coletes do grupo, para o app
refletir os times reais.
- Duas cores, definidas uma vez, valendo para todas as partidas
- Validação: as duas cores precisam contrastar entre si e contra o verde do
  campo, e não podem ficar parecidas com a cor de ação do app
- Duplas prontas como atalho: preto/branco, azul/vermelho, laranja/verde-água,
  roxo/amarelo

────────────────────────────────────────
5. INVENTÁRIO DE TELAS
────────────────────────────────────────
1. Login e cadastro
2. Elenco (lista de jogadores) + cadastro/edição de jogador
3. Registro de partida (fluxo de 4 etapas)
4. Gerador de times  ← prioridade
5. Ranking
6. Configurações da pelada

O app abre no gerador de times, não no ranking.

────────────────────────────────────────
6. TELA-ESTRELA EM DETALHE — GERADOR DE TIMES
────────────────────────────────────────
Um campo de fut7 visto de cima, na vertical, ocupando a maior parte da tela,
com os dois times já posicionados na formação real 1-2-3-1 (1 goleiro,
2 zagueiros, 2 alas, 1 meia, 1 atacante por time).

Cada jogador em campo é um círculo com a FOTO dele, cercado por um ANEL na
cor do colete do seu time. A foto é o protagonista; o time é contexto.
Entre a foto e o anel existe um halo de 1px na cor do fundo — sem ele, foto
escura encostada em anel escuro faz o anel desaparecer.

Time A sempre na metade de baixo, time B na de cima. Nunca inverter.

Estrutura vertical da tela:
- Cabeçalho: data da pelada à esquerda, contador de presentes como chip
- Campo: ocupa o espaço disponível
- Abaixo do campo: barra com o rating total de cada time e a DIFERENÇA entre
  eles ao centro. Este elemento é essencial — é o que prova visualmente que
  os times estão equilibrados, que é a promessa do produto
- Rodapé: botão "sortear de novo" (outline) e "confirmar" (preenchido)

Tocar num jogador abre um painel que sobe de baixo, cobrindo cerca de 45%
da altura, com o campo ainda visível acima. O painel traz: foto, nome,
badges das duas posições, quatro blocos de estatística (gols, assistências,
aproveitamento, rating) e a lista de candidatos do outro time para troca,
ordenados por proximidade de rating.

────────────────────────────────────────
7. IDENTIDADE VISUAL — "REFLETOR"
────────────────────────────────────────
Tema escuro. Jogo noturno visto da arquibancada. Carvão neutro, sem viés de
matiz — de propósito: as cores dos times são configuráveis pelo usuário e o
shell não pode brigar com nenhuma escolha.

Paleta:
- Fundo da tela: #0F1113
- Cards: #191C20
- Blocos dentro de card: #23272D
- Bordas: #2A2F36
- Texto principal: #ECEFF3
- Texto secundário: #99A1AC
- Texto apagado: #6C737D
- Cor de ação (única cor de marca): âmbar #FFB020
- Fundo de chip ativo: #3A2A08
- Texto sobre âmbar: #241500
- Campo: verde #24513B, linhas brancas a 20% de opacidade
- Time A: anel #14171C (preto) · Time B: anel #F5F7FA (branco)
- Erro e validação: #E4614C

Tipografia: Inter, pesos 400 e 600 apenas. Escala 28 / 20 / 15 / 13 / 11.
Todos os números com tabular figures — o app é cheio de estatística em
coluna e desalinhamento estraga a percepção de qualidade.

Forma: cantos de 8px em controles, 12px em cards, círculo em avatares.
Espaçamento em base 4 (4, 8, 12, 16, 24, 32). Bordas de 0.5 a 1px.
Sem sombras, sem gradientes, sem brilhos. Sentence case sempre.

Marca: o símbolo é um losango — sete pontos ligados por linhas a um pivô
central, como um diagrama tático visto de cima. Na assinatura, "Fut" em
branco e "Mensal" em âmbar.

────────────────────────────────────────
8. REGRAS INVIOLÁVEIS
────────────────────────────────────────
- O âmbar #FFB020 aparece SOMENTE em: ações, seleção e números em destaque.
  Nada mais no app usa âmbar.
- O verde do campo é o ÚNICO verde do app.
- Nada identifica um time apenas por cor — sempre acompanha texto ou rótulo.
- Alvo de toque mínimo de 44px, mesmo quando o elemento visual é menor.
- Nenhuma cor hardcoded fora da paleta acima.

────────────────────────────────────────
9. CASOS DE BORDA QUE O DESIGN PRECISA COBRIR
────────────────────────────────────────
- Menos de 14 presentes: slots vazios visíveis no campo, como círculos
  tracejados. Confirmar continua permitido — pelada com 11 é pelada
- Número ímpar: o time com um a menos recebe o slot vazio no atacante
- Nenhum goleiro presente: slots de goleiro tracejados, sem bloquear
- Mais de 14 presentes: excedentes numa faixa "fora" abaixo do campo
- Jogador sem foto: iniciais, mais um badge pequeno com a inicial do time
- Nome longo: truncar sob o token, nome completo no painel
- Nenhum presente selecionado: campo vazio com uma linha ao centro
- COLD START — o mais importante: nas primeiras semanas quase ninguém terá
  partidas registradas e o rating não vai diferenciar ninguém. O app precisa
  comunicar isso com naturalidade ("poucos dados ainda — times divididos por
  posição"), parecendo intencional e não quebrado. É o estado que o
  organizador mais vai ver no começo

────────────────────────────────────────
10. O QUE GERAR AGORA
────────────────────────────────────────
Comece pela tela do GERADOR DE TIMES, no estado normal: 14 jogadores
presentes, times completos, nomes brasileiros curtos, ratings entre 6.2 e
8.6, metade dos jogadores sem foto para exercitar o estado de iniciais.

Depois dela, vamos iterar antes de partir para as outras telas.
```

---

## 2 · Rodada 2 — paleta monocromática verde (cole inteiro)

> Substitui a paleta acromática da primeira rodada. O carvão neutro fez o campo virar uma ilha de cor num app preto.

```
Vamos ajustar a paleta. A estrutura e o funcionamento estão certos, o
problema é cromático: o verde do campo é o único elemento com cor na tela
inteira, então ele parece uma imagem colada num app preto, em vez de ser o
ambiente do app.

MUDANÇA PRINCIPAL
O carvão deixa de ser neutro e passa a ser esverdeado. O app inteiro vive na
mesma família de verde, do quase-preto ao verde do campo. O campo deixa de
ser exceção e passa a ser o membro mais claro da família.

NOVA PALETA (substitui a anterior por completo)
- Fundo da tela: #0A100C
- Cards: #101A14
- Blocos dentro de card: #17241B
- Bordas: #223329
- Campo: #1E4231 — o verde mais claro da escala, o topo da família
- Linhas do campo: branco a 18% de opacidade
- Texto principal: #E4EDE7
- Texto secundário: #93A79B
- Texto apagado: #64756A
- Cor de ação (única cor de marca): âmbar #FFB020
- Fundo de chip ativo: #3A2A08
- Texto sobre âmbar: #241500
- Erro: #E4614C

O âmbar continua sendo a única cor fora da família verde, e continua restrito
a ações, seleção e números em destaque. Ele funciona ainda melhor agora, por
ser complementar ao verde.

DIFERENCIAÇÃO DOS TIMES
Cada time precisa de território visual próprio. Quatro ajustes:

1. As duas metades do campo ganham tons distintos: a metade de cima recebe
   uma camada branca a 4,5% de opacidade, a de baixo uma camada preta a 14%.
   Sutil, mas suficiente para cada time ter um lado. Sem cores novas.

2. Rótulo de time dentro do campo, nos cantos: "time A · preto" no canto
   inferior esquerdo e "time B · branco" no superior esquerdo, em texto
   pequeno com um ponto na cor do time ao lado. Hoje só dá para saber quem é
   quem lendo o rodapé.

3. A barra de equilíbrio vira DUAS caixas separadas, uma por time, cada uma
   com uma barra lateral de 3px na cor do seu time — a do time A à esquerda,
   a do time B à direita, com os cantos arredondados só do lado oposto à
   barra. A diferença fica solta entre as duas caixas, em âmbar, sem caixa.
   Abaixo, uma linha discreta com o veredito ("times equilibrados").

4. Os tokens do time branco precisam ler como brancos de verdade. Na versão
   atual os dois times parecem escuros e isso mata a leitura à distância.
   Anel de 3px em #F5F7FA para o time branco e #14171C para o preto, com o
   halo de 1px entre a foto e o anel — no time preto o halo deve ser claro
   (#7D8899) e no branco escuro (#0A100C), para o anel nunca sumir contra o
   fundo do círculo.

HIERARQUIA DE SUPERFÍCIES
Com tudo escuro, os cards precisam existir por diferença de luminosidade, não
por borda. Fundo #0A100C, card #101A14, bloco interno #17241B: três degraus
perceptíveis. Nenhum card deve ter a mesma cor do fundo da tela.

Mantenha tudo o mais: estrutura, formação 1-2-3-1, posições, comportamento,
tipografia e espaçamentos.
```

---

## 3 · Prompts de refino (um por vez, depois da rodada 2)

```
O anel de time precisa de um halo de 1px na cor do fundo entre a foto e
o anel. Sem isso, foto escura encostada em anel escuro faz o anel sumir.
```

```
Abaixo do campo, adicione uma barra mostrando o rating total de cada time
e a diferença entre eles ao centro. É o elemento que prova visualmente que
os times estão equilibrados — é a promessa do produto.
```

```
Mostre o estado de borda: apenas 11 jogadores presentes em vez de 14.
Os slots vazios devem aparecer no campo como círculos tracejados.
```

```
Crie a versão do painel que sobe quando toco num jogador: perfil com foto,
posição primária e secundária, quatro blocos de estatística (gols,
assistências, aproveitamento, rating) e a lista de candidatos do outro
time para troca.
```

---

## 4 · Prompts das outras telas

> O PRD já descreve todas elas. Estes prompts são atalhos para pedir uma de cada vez, depois que o gerador estiver aprovado.

**Elenco**
```
Agora a tela de elenco: lista dos jogadores cadastrados, cada um como um
card compacto com foto, apelido, badges das duas posições e as estatísticas
principais. Busca no topo, filtro por posição em chips horizontais, botão
flutuante âmbar para adicionar.
```

**Cadastro de jogador**
```
Tela de cadastro de jogador. O seletor de posição não deve ser um dropdown
— quero um mini-campo de fut7 com as cinco posições tocáveis, onde escolho
a posição principal e a de quebra-galho. É a interação mais divertida do
app e reforça o conceito.
```

**Registro de partida**
```
Fluxo de registro de partida em etapas, uma decisão por tela: data e local,
depois quem jogou em cada time, depois o placar, depois gols e assistências
por jogador com steppers de menos e mais.
```

**Ranking**
```
Tela de ranking: tabela ordenável por rating, gols, assistências e
aproveitamento. Top 3 com destaque sutil em fundo âmbar escuro, sem pódio
ilustrado. Jogadores com menos partidas que o mínimo aparecem numa seção
separada "ainda sem ranking".
```

**Configurações da pelada**
```
Tela de configurações com o seletor das duas cores dos coletes do grupo.
Precisa ter preview ao vivo mostrando os dois anéis sobre um recorte do
campo, e duplas prontas como atalho: preto/branco, azul/vermelho,
laranja/verde-água, roxo/amarelo.
```

---

## 5 · O que observar no resultado

- **Halo do anel** — foto escura + anel escuro sem separação é o erro mais provável.
- **Números alinhados** — se as colunas do ranking tremem, faltou tabular-nums.
- **Âmbar disciplinado** — se apareceu âmbar em algo que não é ação, seleção ou número herói, a regra da paleta furou.
- **Card vs. fundo** — se um card tem a mesma cor da tela, a hierarquia de superfícies não foi aplicada.
- **Time branco lendo branco** — se os dois times parecem escuros, o anel não está sendo respeitado.
- **Formação correta** — 1-2-3-1 por time, time A sempre na metade de baixo.
- **Verde único** — se apareceu outro verde além do campo, corrigir.

## 6 · Depois do protótipo

O Claude Design exporta para Claude Code e para o Lovable. Duas rotas:

- **Claude Code** — implementar direto no Expo, usando `handoff-gerador-de-times.md` como spec técnico complementar.
- **Lovable** — prototipar as telas com Supabase por trás, sem tocar no app Expo ainda.

E de volta aqui: colar o print do resultado e rodar `/design-critique` e `/accessibility-review` do plugin `design`.
