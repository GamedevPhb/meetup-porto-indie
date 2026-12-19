# 02 · Missão 2: do GDD ao jogo, em sprints

**Tempo na oficina:** 45 minutos (Sprints 0 a 4). **Em casa:** Sprints 5 a 9.
**Você sai com:** um jogo que abre, roda e dá pra vencer ou perder.

> Sprint = um passo pequeno que termina com algo **testável**. É como um commit: cada passo funciona antes de começar o próximo.

## O ritmo de cada sprint

```
PEDIR  ->  RODAR  ->  TESTAR  ->  AJUSTAR  ->  salvar (checkpoint)
```

1. **Peça** só o prompt da sprint atual.
2. **Rode** o jogo na Godot (F5).
3. **Teste** com o "Pronto quando" da sprint. Jogue de verdade.
4. **Ajuste**: diga à IA o que ficou diferente do esperado.
5. **Checkpoint**: copie a pasta do projeto (ou faça um commit) antes da próxima sprint.

Deu erro? Vá para `03-quando-der-erro.md`.

---

## Prompt 0 · O planejador (rode uma vez, antes de tudo)

**Quando usar:** com o GDD aprovado, no começo da Missão 2.

```
Aqui está o GDD do meu jogo. Seu trabalho agora é PLANEJAR, não programar.

Quebre o desenvolvimento em sprints de 30 a 45 minutos cada. Regras:
- Cada sprint termina com algo que eu consigo rodar e testar.
- A primeira coisa a construir é a mecânica principal, porque é o maior risco:
  se a ação central não for divertida, nada mais importa.
- Deixe efeitos visuais, sons e polimento para o final.
- Para cada sprint, entregue: objetivo, lista de tarefas, e "Pronto quando" com
  3 a 5 itens que eu possa verificar jogando.
- Marque quais sprints cabem em uma oficina de 45 minutos (versão mínima jogável)
  e quais ficam para depois.
Não escreva código. Me mostre o plano e pergunte se quero mudar algo.

GDD:
[cole o GDD aqui]
```

**Compare** o plano da IA com a lista abaixo. Se ela esqueceu algo importante, peça para ajustar.

---

## Sprint 0 · Projeto e cena base

```
Vamos começar a Sprint 0: projeto e cena base. Quero:
1. A estrutura de pastas recomendada para este jogo (cenas, scripts, recursos, arte, áudio).
2. Uma cena principal (Main) com um Node2D como raiz, definida como cena inicial do projeto.
3. As configurações de projeto que preciso ajustar (resolução da janela e modo de esticar).
4. Um passo a passo para criar o projeto do zero na Godot, assumindo que nunca usei.
Ainda sem mecânica do jogo.
```

**Pronto quando:** você aperta F5 e abre uma janela vazia na resolução escolhida, sem erros.

**Para pensar:** por que organizar pastas **antes** de ter arquivos?

---

## Sprint 1 · A mesa e as bolas

```
Sprint 1: mesa e bolas. Quero uma cena de mesa de sinuca vista de cima:
- Uma mesa retangular com bordas (paredes) que fazem as bolas ricochetearem.
- Uma bola branca e um grupo de bolas coloridas dispostas em triângulo.
- As bolas são corpos físicos que colidem entre si e com as paredes.
- Sem gravidade (vista de cima), com atrito/amortecimento para que as bolas
  desacelerem e parem sozinhas.
- Bolas e paredes com material físico que dê um ricochete convincente.
Use formas simples como placeholder (círculos e retângulos). Explique qual tipo de
nó usar para cada coisa e por quê. Ainda sem tacada: eu só quero ver as bolas lá.
```

**Pronto quando:**
- A mesa aparece com a bola branca e o triângulo de bolas.
- Se você empurrar uma bola pelo editor/depurador, ela bate nas paredes e volta.
- As bolas desaceleram e **param** sozinhas.

**Para pensar:** o que faz uma bola de sinuca parar na vida real? Como isso vira um número no jogo?

---

## Sprint 2 · A tacada

```
Sprint 2: a tacada. Quero controlar a bola branca assim:
- Segurar o botão do mouse sobre a bola branca e arrastar PARA TRÁS define a direção
  e a força (como um estilingue). Soltar executa a tacada.
- Enquanto arrasto, mostrar uma linha de mira indicando a direção e uma indicação de força.
- A força tem um limite máximo.
- Enquanto qualquer bola estiver se movendo, NÃO deixar o jogador dar outra tacada.
Explique como detectar que "todas as bolas pararam". Mantenha o código da tacada
separado do código da bola, e use sinais para avisar quando a tacada acontece e
quando todas as bolas param.
```

**Pronto quando:**
- Arrastar e soltar manda a bola branca na direção certa (para o lado oposto do arrasto).
- Quanto mais longe eu arrasto, mais forte é a tacada, até o limite.
- Não consigo tacar enquanto as bolas ainda estão rolando.

**Para pensar:** por que a mira é "para trás"? Que outra forma de controle funcionaria?

---

## Sprint 3 · Caçapas e pontos

```
Sprint 3: caçapas. Quero:
- 6 caçapas (4 cantos e 2 laterais) como áreas que detectam quando uma bola entra.
- Quando uma bola colorida entra, ela some e eu ganho pontos (sinal avisando a pontuação).
- Se a bola BRANCA entrar, é falta: ela volta para uma posição inicial e eu perco algo
  (por enquanto, apenas mostrar uma mensagem na tela).
- Um placar simples na tela com a pontuação.
Explique como evitar que uma bola seja contada duas vezes.
```

**Pronto quando:**
- Bolas coloridas somem ao entrar na caçapa e o placar sobe.
- A bola branca volta ao jogo depois de cair.
- Nenhuma bola vale pontos duas vezes.

---

## Sprint 4 · Fase, vitória e derrota

```
Sprint 4: regras da fase. Do GDD, implemente:
- Um número limitado de tacadas por fase, mostrado na tela.
- Um objetivo da fase (ex.: encaçapar N bolas ou atingir X pontos).
- Vitória: objetivo cumprido antes das tacadas acabarem. Derrota: tacadas acabaram.
- Telas simples de vitória e derrota, com botão para reiniciar.
- A contagem de uma tacada só termina quando todas as bolas param.
Mantenha as regras num único script de "gerente da fase", com sinais para a interface.
```

**Pronto quando:** dá para **ganhar** e dá para **perder**, e o botão reinicia a fase. ✅ **Esse é o seu protótipo mínimo.**

> **Checkpoint importante:** faça uma cópia do projeto agora. O resto é em cima disso.

**Para pensar:** o seu jogo já tem as quatro coisas? Mover, agir, objetivo e fim.

---

# A partir daqui: em casa

## Sprint 5 · O loop roguelike

```
Sprint 5: o loop roguelike. Quero uma "partida" (run) formada por uma sequência de fases:
- Um gerente global (autoload) que guarda o estado da partida: fase atual, tacadas,
  pontos e os perks adquiridos.
- A dificuldade sobe a cada fase (por exemplo: menos tacadas, objetivo maior,
  mais bolas). Deixe esses valores num lugar fácil de ajustar, fora do código das regras.
- Ao vencer uma fase, vai para a próxima. Ao perder, a partida acaba e volta ao menu.
- Uma tela de fim de partida com o resumo (até que fase cheguei).
Explique como o estado da partida sobrevive à troca de cena.
```

**Pronto quando:** consigo jogar 3 fases seguidas, cada uma mais difícil, e perder volta ao início.

---

## Sprint 6 · Perks

```
Sprint 6: perks. Quero um sistema em que, depois de vencer cada fase, o jogo me mostra
3 perks aleatórios e eu escolho 1.
- Cada perk é um recurso (Resource) com nome, descrição e efeito, para eu criar perks novos
  sem mexer no código principal.
- Um gerente de perks que aplica os efeitos nos momentos certos da tacada (usando sinais).
- Comece com estes 4 perks: [escolha os seus. Exemplo: +1 tacada; mira mais longa;
  tacada mais forte; a bola branca ricocheteia mais].
- Perks adquiridos ficam guardados na partida e aparecem na tela.
Explique como adicionar um perk novo sem alterar o código existente.
```

**Pronto quando:** escolho um perk, ele muda o jogo de forma visível, e criar o quinto perk não exige mexer nas regras.

> **A decisão é sua:** quais perks existem e o que eles fazem é a alma do jogo. Use o `05-extras.md` para brainstorm, mas **escolha você**.

---

## Sprint 7 · Obstáculos e fases desafiadoras

```
Sprint 7: fases desafiadoras. Quero que cada fase seja definida por dados, não por código:
- Um recurso "Definição de fase" com: tacadas, objetivo, quantidade e posição das bolas,
  e lista de obstáculos.
- Implemente estes obstáculos: [escolha 2 ou 3. Exemplo: bumpers que empurram a bola;
  uma parede que se move; uma zona de gelo com menos atrito].
- Crie 5 fases de exemplo, em ordem de dificuldade crescente.
Explique como eu crio uma fase nova só preenchendo dados.
```

**Pronto quando:** as 5 fases carregam, cada uma com um desafio diferente, e dá para criar uma sexta só preenchendo dados.

---

## Sprint 8 · Efeitos especiais (game feel)

```
Sprint 8: efeitos especiais. Quero que cada ação dê retorno ao jogador:
- Tremor de câmera proporcional à força da colisão ou da tacada.
- Uma pequena pausa no tempo (hit-stop) quando uma bola cai na caçapa.
- Partículas nas colisões e na caçapa.
- Um rastro atrás da bola branca em alta velocidade.
- Um flash rápido ao pontuar.
- Ganchos de som nos eventos principais (tacada, colisão, caçapa, vitória, derrota),
  ainda sem os arquivos de áudio.
Cada efeito deve ter uma intensidade ajustável em um único lugar, para eu regular o
"tempero" sem caçar valores pelo código. Implemente UM efeito por vez e me peça para
testar antes do próximo.
```

**Pronto quando:** tacar e encaçapar **dá vontade de jogar de novo**. Se não dá, ajuste a intensidade, não adicione mais efeitos.

**Para pensar:** qual efeito você tiraria primeiro se a tela estivesse poluída?

---

## Sprint 9 · Interface, polimento e build

```
Sprint 9: interface e entrega. Quero:
1. Revisar a interface: me mostre o que está na tela e sugira o que dá para REMOVER
   ou esconder. Menos é mais.
2. Um menu inicial simples e uma tela de pausa.
3. Salvar a melhor pontuação/fase alcançada.
4. O passo a passo para exportar o jogo (Windows e Web) pela Godot.
Não adicione funcionalidades novas.
```

**Pronto quando:** você manda um arquivo executável para um amigo e ele joga sem instalar nada.

---

## Plano B: se o tempo da oficina apertar

Se na oficina você só chegar na Sprint 3, tudo bem: você tem mesa, tacada e caçapas, que é o coração do jogo. As próximas sprints você faz em casa, no seu ritmo.
