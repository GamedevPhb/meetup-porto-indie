# Guia do aluno

**Desenvolvimento de Jogos com IA: como sair do 0 ao primeiro protótipo**
Porto Indie × UFDPar · com Kauê Victor

Bem-vindo! Você **não precisa ser expert**. Este guia te leva pela mão, na ordem em que a oficina acontece. Se travar em algum ponto, calma: tem uma seção só para isso no final.

---

## 1. A ideia da oficina em um minuto

Fazer um jogo exige muitas ferramentas: engine, programação, arte, som, documento do jogo. A IA acelera tudo isso. Mas jogo feito **só** pela IA costuma ficar igual a todos os outros.

Por isso, aqui funciona assim, no **modo co-op**:

| | Você (Player 1) | A IA (Player 2) |
|---|---|---|
| Faz | Ideia, gosto, decisão, identidade | Código, rascunhos, variações, tarefa repetitiva |
| Pergunta-chave | "Isso é o que eu quero?" | "Como eu faço isso?" |

**A regra da oficina: você dirige, a IA executa.**

> Analogia: a IA é como o **autocompletar do celular**. Ela sugere o que já foi escrito. Quem imagina o novo é você.

---

## 2. Antes de começar (checklist)

- [ ] Godot 4.x instalada e abrindo.
- [ ] Uma IA de conversa aberta (Claude, ChatGPT ou outra).
- [ ] Uma pasta no computador só para o seu projeto.
- [ ] Este repositório aberto (principalmente a pasta `prompts/`).
- [ ] Papel e caneta para a Missão 1.

---

## 3. Como conversar com a IA

### 3.1 Prompt bom é briefing, não pedido de desejo

| Pedido de desejo | Briefing |
|---|---|
| "Faz um jogo de sinuca pra mim." | "Uso Godot 4. Quero uma mesa 2D vista de cima com uma bola que quica nas paredes. Entregue um script só, com comentários." |

Um briefing tem **4 partes**:

1. **Contexto:** o que você usa e onde está.
2. **Objetivo:** o que você quer que aconteça.
3. **Limite:** o tamanho do pedido (um script, um passo).
4. **Formato:** como quer a resposta (comentada, em passos).

Dica: é como abrir uma *issue* bem escrita no GitHub.

### 3.2 Passos pequenos vencem pedidos gigantes

```
PEDIR  ->  RODAR  ->  TESTAR  ->  AJUSTAR
```

Peça **uma coisa pequena**, rode, jogue de verdade, diga o que mudar e repita. É como **commits pequenos**: cada passo funciona antes do próximo. Um pedido gigante gera cem erros de uma vez.

### 3.3 Cole as "regras de ouro" no início

O arquivo `prompts/00-regras-de-ouro.md` é um texto que você cola **no começo de toda conversa**. Ele ensina a IA a trabalhar do jeito certo com você.

---

## 4. O mapa da tarde

| Horário | O que acontece |
|---|---|
| 14h00 | Abertura |
| 14h10 | O cenário: como o jogo mudou |
| 14h30 | **Missão 1** · Da ideia ao pitch |
| 14h50 | Preparar o protótipo |
| 15h05 | **Missão 2** · Primeiro protótipo |
| 15h50 | Pausa |
| 16h05 | Identidade: o que é seu |
| 16h20 | **Missão 3** · Tirar o genérico |
| 16h50 | Mostra e conta |

---

## 5. Missão 1 · Da ideia ao pitch (20 min)

**Você sai com:** pitch de uma linha e GDD de uma página.

> **GDD** = *Game Design Document*, o "manual do jogo". É a **issue principal** do projeto.

1. **Pense sozinho (3 min, sem IA).** Anote a ideia do seu jeito.
2. **Converse com a IA.** Use o **Prompt A** de `prompts/01-gdd.md`. Ela **pergunta**, você **responde**. Ela não sugere ideias.
3. **Fixe o pitch.** Uma frase: quem joga, o que faz e por que é legal.
4. **Gere o GDD de uma página** com o **Prompt B**.

**Pergunta para pensar:** se eu tirar o seu "elemento único", o jogo continua sendo seu?

---

## 6. Missão 2 · Primeiro protótipo (45 min)

**Você sai com:** um jogo que abre, roda e dá pra vencer ou perder.

### O protótipo mínimo tem só quatro coisas

| | O quê |
|---|---|
| **Mover** | Algo responde ao seu controle |
| **Agir** | Uma ação central (pular, coletar, tacar) |
| **Objetivo** | Algo para conquistar |
| **Fim** | Dá pra ganhar ou perder |

Se tem as quatro, **já é jogo**. O resto é polimento.

### Passo a passo

1. Abra `prompts/02-sprints.md`.
2. Rode o **Prompt 0** (planejador) com o seu GDD.
3. Faça as **Sprints 0 a 4**, uma por vez, na ordem.
4. Em cada sprint: **peça, rode (F5), teste, ajuste**.
5. Só passe para a próxima sprint quando o "Pronto quando" estiver verdadeiro.
6. Depois da Sprint 4, **copie a pasta do projeto**. Esse é o seu checkpoint.

**Se na oficina você só chegar na Sprint 3, tudo bem.** As outras você faz em casa.

---

## 7. Missão 3 · Tirar o genérico (30 min)

**Você sai com:** um protótipo com identidade própria.

Jogo feito no automático tem **cinco marcas**: interface poluída, sons genéricos, músicas genéricas, assets genéricos e ideia sem novidade.

### As 5 perguntas antes de mostrar o jogo

1. A tela está limpa? Dá pra tirar algo?
2. Fui eu que escolhi os sons?
3. A música combina com o clima do jogo?
4. Os visuais seguem um estilo só?
5. Qual é a ideia que só eu teria?

**O que fazer:** escolha **3** perguntas que o seu jogo mais falha, use os prompts de `prompts/04-tirar-o-generico.md`, **troque por decisão sua** e **compare** antes e depois.

---

## 8. Mostra e conta

Cada pessoa tem **1 minuto**:

1. **Jogue:** mostre o seu jogo rodando.
2. **Conte:** qual é a ideia que só você teria?
3. **Divida:** onde a IA ajudou e onde ela errou.

---

## 9. Quando travar

### 9.1 Quando a IA travar, devolva o erro pra ela

1. **Copie o erro**, a mensagem inteira, do jeito que apareceu.
2. **Diga o esperado:** o que deveria acontecer e o que aconteceu.
3. **Cole o código** só do trecho que importa, com o nome do arquivo.

É como um **bug report**. Use os prompts de `prompts/03-quando-der-erro.md`.

### 9.2 Se a IA entrou em loop

Pare, e use o **Prompt 3** de `03-quando-der-erro.md` para recomeçar o problema do zero.

### 9.3 Se você não entendeu o que a IA fez

Use o **Prompt 4** do mesmo arquivo: ele pede uma explicação com analogia e te faz perguntas para você conferir se entendeu.

---

## 10. Mini glossário da Godot (com analogias)

| Termo | O que é | Analogia |
|---|---|---|
| **Cena** | Um conjunto de nós salvo num arquivo, reutilizável | Um componente reutilizável de uma interface |
| **Nó** | A peça básica de tudo na Godot | Um bloco da árvore de elementos |
| **Script** | O código que dá comportamento a um nó | A lógica de um componente |
| **Sinal** | Um aviso que um nó emite quando algo acontece | Uma notificação push |
| **RigidBody2D** | Corpo que obedece à física | Um objeto com física ligada |
| **Area2D** | Zona que detecta quem entra | Um sensor invisível |
| **Resource** | Um arquivo de dados que você edita sem mexer no código | Um arquivo de configuração |
| **Autoload** | Script que fica sempre ligado, de qualquer cena | Um serviço global sempre rodando |

---

## 11. Para fazer em casa

Continue em `prompts/02-sprints.md`:

- **Sprint 5:** loop roguelike (fases em sequência).
- **Sprint 6:** perks.
- **Sprint 7:** obstáculos e fases desafiadoras.
- **Sprint 8:** efeitos especiais (game feel).
- **Sprint 9:** interface, polimento e exportar o jogo.

E use `prompts/05-extras.md` para brainstorm de perks, balanceamento, playtest, devlog e página do jogo.

---

## 12. O que levar daqui

1. **A IA é o segundo jogador, não o diretor.**
2. **A ideia e o gosto continuam sendo seus.**
3. **Teste cedo, em passos pequenos.**

Continue com a gente: Instagram **@kauevictor.dev**.
