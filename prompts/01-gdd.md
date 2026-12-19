# 01 · Missão 1: da ideia ao GDD

**Tempo na oficina:** 20 minutos. **Você sai com:** pitch de uma linha + GDD de uma página.

> GDD = Game Design Document, o "manual do jogo". Pense nele como a **issue principal** do seu projeto: tudo o que a IA vai construir depois nasce dele.

## Passo 0 · Pense sozinho (3 minutos, sem IA)

Anote no papel, do seu jeito:

- Que jogo é esse, em uma frase?
- Qual a sensação que ele precisa dar quando você joga?
- O que ele tem que NINGUÉM mais tem?

A IA entra **depois**. A ideia é sua.

---

## Prompt A · A entrevista (use este primeiro)

**Quando usar:** logo depois de anotar suas ideias. Aqui a IA **pergunta**, você **decide**.

```
Quero criar o GDD do meu jogo. NÃO escreva o GDD ainda.
Primeiro, me entreviste: faça UMA pergunta por vez, espere a minha resposta e só
então faça a próxima. Faça no máximo 10 perguntas, nesta ordem de assunto:

1. Pitch: o que é o jogo e o que o jogador faz.
2. Sensação: o que o jogador deve sentir ao jogar.
3. Ação principal: o que o jogador faz a cada segundo.
4. Objetivo de cada fase e como se perde.
5. Progressão: o que muda de uma fase para outra.
6. Roguelike: o que se perde ao morrer e o que se mantém.
7. Perks ou poderes: como o jogador os ganha e como eles mudam o jogo.
8. Desafio: que obstáculos ou regras deixam as fases difíceis.
9. Visual e som: referências de sensação (não peça para você mesmo inventar).
10. Escopo: o que cabe em uma versão jogável pequena e o que fica para depois.

Se uma resposta minha for vaga, faça uma pergunta de aprofundamento antes de seguir.
Não sugira ideias por conta própria. Se eu disser "não sei", ofereça 3 opções e
deixe eu escolher.

Minha ideia inicial: [cole aqui o que você anotou no Passo 0]
```

**Pronto quando:** a IA terminou as perguntas e você respondeu todas com as **suas** palavras.

---

## Prompt B · O GDD de uma página

**Quando usar:** depois da entrevista, na mesma conversa.

```
Com base nas minhas respostas, escreva o GDD de UMA PÁGINA do meu jogo, usando
exatamente esta estrutura. Use as minhas palavras e decisões, não invente nada novo.
Onde faltar informação, escreva "A DEFINIR" em vez de preencher por conta própria.

# [Nome do jogo]
## Pitch (uma frase)
## Pilares (3 ideias que guiam todas as decisões)
## Loop principal (o que o jogador faz a cada tacada/ação)
## Loop da partida (da primeira fase até perder ou vencer)
## Controles
## Regras e condições de vitória e derrota
## Progressão e dificuldade
## Perks / poderes (lista com nome e efeito)
## Obstáculos e desafios
## Sensação, visual e som (referências, sem arte pronta)
## Escopo: versão mínima jogável x depois
## Riscos (o que pode dar errado)

Ao final, liste as 5 decisões que ainda estão "A DEFINIR".
```

**Pronto quando:** você tem uma página que, lida em voz alta, descreve **o seu** jogo.

---

## Prompt C · Revisor crítico (opcional, em casa)

**Quando usar:** quando quiser testar se o GDD aguenta. Aqui a IA **não escreve**, só questiona.

```
Leia o GDD abaixo como um designer de jogos experiente e cético.
NÃO reescreva nada. Aponte:
1. As 3 maiores lacunas ou contradições.
2. O que vai ser difícil de implementar e por quê.
3. O que está genérico, que qualquer jogo do mesmo estilo teria.
4. Três perguntas que eu deveria me fazer antes de começar a programar.

[cole o GDD aqui]
```

---

## Prompt D · GDD completo (opcional, em casa)

**Quando usar:** com a versão de uma página aprovada, se quiser um documento mais detalhado.

```
Expanda o GDD de uma página abaixo em um GDD completo, mantendo TODAS as minhas
decisões. Para cada seção, acrescente: detalhes de regras, casos de borda
(o que acontece se...), números iniciais sugeridos marcados como "[AJUSTAR]" e
perguntas em aberto. Não troque nenhuma decisão minha.

[cole o GDD de uma página aqui]
```

---

## Perguntas para pensar (sem IA)

- Se eu tirar o seu "elemento único", o jogo continua sendo seu?
- Qual é a menor versão desse jogo que já seria divertida?
- Um desconhecido entenderia o jogo só lendo a sua primeira linha?
