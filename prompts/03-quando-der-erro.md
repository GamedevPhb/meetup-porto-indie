# 03 · Quando a IA travar (ou o código quebrar)

**Regra de ouro:** devolva o erro para a IA. É como abrir um **bug report**: o erro, o que você esperava e o código.

---

## Prompt 1 · Deu uma mensagem de erro

```
Deu um erro na Godot. Aqui estão os detalhes:

ERRO (copie a mensagem inteira, do painel "Depurador" ou "Saída"):
[cole aqui]

O QUE EU ESTAVA FAZENDO:
[ex.: rodei a cena principal depois de criar o script da tacada]

O QUE EU ESPERAVA:
[ex.: a bola branca andar ao soltar o mouse]

CÓDIGO DO ARQUIVO COM PROBLEMA ([nome do arquivo]):
[cole o script inteiro]

ESTRUTURA DA CENA (nós e quem é filho de quem):
[ex.: Main > Mesa > BolaBranca (RigidBody2D) > Sprite2D, CollisionShape2D]

Explique a causa em linguagem simples e me dê a correção. Corrija só o que está quebrado,
sem reescrever o resto.
```

---

## Prompt 2 · Não deu erro, mas não funciona como deveria

```
O jogo roda sem mensagem de erro, mas o comportamento está errado.

O QUE ACONTECE: [descreva o que você vê]
O QUE DEVERIA ACONTECER: [descreva o esperado]
QUANDO ACONTECE: [sempre? só com força alta? só na primeira bola?]

CÓDIGO RELACIONADO:
[cole os scripts relevantes]

Antes de corrigir, me diga as 3 causas mais prováveis e o que eu posso olhar ou imprimir
na tela para descobrir qual é a verdadeira.
```

---

## Prompt 3 · A IA entrou em loop (corrige, quebra, corrige, quebra)

```
Vamos parar e recomeçar este problema do zero. Esqueça as tentativas anteriores.

1. Em uma frase, qual é o problema?
2. Qual é o menor teste que isola o problema? (um projeto de 1 cena, se preciso)
3. Só depois me dê UMA solução, explicando por que as outras tentativas falharam.

CÓDIGO ATUAL: [cole]
```

---

## Prompt 4 · Eu não entendi o que a IA fez

```
Explique o código abaixo como se eu estivesse aprendendo programação agora.
Use uma analogia do mundo digital (apps, redes sociais, jogos) e vá linha por linha
nos trechos importantes. Depois, me faça 3 perguntas para eu verificar se entendi.

[cole o código]
```

---

## Erros clássicos de Godot (confira antes de pedir ajuda)

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `Invalid call. Nonexistent function` | A IA usou uma função da Godot 3 ou inventou uma | Diga: "Isso não existe na Godot 4. Use o equivalente da Godot 4." |
| `Node not found` | O caminho do nó está errado ou o nome mudou | Confira o nome do nó na árvore da cena e envie a árvore à IA |
| Nada acontece ao apertar F5 | Cena principal não definida | Configurações do Projeto > Aplicação > Cena principal |
| O script não faz efeito | Script não está anexado ao nó | Selecione o nó e confira o ícone de script |
| A bola atravessa a parede | Velocidade alta demais (colisão "pula" a parede) | Peça: "ative a detecção contínua de colisão nas bolas" |
| As bolas nunca param | Falta amortecimento | Peça: "aumente o amortecimento linear e angular das bolas" |
| O mouse não é detectado | Mapa de entrada ou área de clique | Peça para a IA explicar como o clique foi detectado |
