# GDD de exemplo · Sinuca roguelike

> **Rascunho a partir da ideia do Kauê. Serve de modelo para comparar com o GDD que você vai criar.** Itens marcados com **[AJUSTAR]** ou **A DEFINIR** são decisões que o criador do jogo precisa tomar. Não copie: faça o seu.

## Nome
**A DEFINIR**

## Pitch
Uma sinuca roguelike em que você tem poucas tacadas para limpar mesas cada vez mais malucas, e a cada mesa escolhe um perk que muda as regras da física a seu favor.

## Pilares
1. **A tacada é satisfatória.** Cada colisão, caçapa e combo precisa dar retorno (efeitos, som, câmera).
2. **Cada mesa é um quebra-cabeça.** O desafio vem de pensar a tacada, não de reflexo.
3. **Os perks quebram as regras.** A graça é montar uma combinação absurda que só a sua partida teria.

## Loop principal (a cada tacada)
Mirar → definir a força → tacar → ver o caos → pontuar ou errar → esperar as bolas pararem → próxima tacada.

## Loop da partida (a cada run)
Mesa → objetivo cumprido → escolhe 1 de 3 perks → mesa mais difícil → ... → as tacadas acabam → fim da run → recomeçar do zero (mantendo só o que o roguelike permitir).

## Controles
- Mouse: arrastar para trás a partir da bola branca para mirar e dar força; soltar para tacar.
- Teclado (opcional): `R` reiniciar, `Esc` pausar.

## Regras e condições
- Mesa vista de cima, com 6 caçapas.
- Cada fase tem **N tacadas** e um **objetivo** (ex.: encaçapar X bolas ou atingir Y pontos).
- **Vitória:** cumprir o objetivo antes das tacadas acabarem.
- **Derrota:** as tacadas acabam sem cumprir o objetivo.
- **Falta:** a bola branca cai na caçapa. Ela volta à mesa e o jogador perde [**AJUSTAR:** 1 tacada / pontos].
- Uma tacada só termina quando todas as bolas param.

## Progressão e dificuldade
| Elemento | Como sobe |
|---|---|
| Tacadas por fase | Diminuem aos poucos |
| Objetivo | Aumenta |
| Obstáculos | Mais e mais variados |
| Chefes | Fases especiais, ex.: a cada 5 mesas **[AJUSTAR]** |

Quantidade de mesas na partida: **A DEFINIR** (sugestão para o MVP: 5).

## Perks (exemplos, escolha os seus)
| Perk | Efeito | Risco / custo |
|---|---|---|
| Tacada extra | +1 tacada por fase | Perk "óbvio": pouco divertido sozinho |
| Mira longa | A linha de mira prevê o ricochete | Pode deixar o jogo fácil demais |
| Soco | Tacada mais forte | Bolas mais difíceis de controlar |
| Ricochete | A bola branca ganha mais quique | Mais caos |
| Bola explosiva | A primeira bola que cai empurra as vizinhas | Pode limpar a mesa sozinha |
| Caçapa gigante | Uma caçapa fica maior por uma tacada | Ponto fácil demais |
| Câmera lenta | A última bola cai em câmera lenta com bônus | Só efeito, sem ganho real |

## Obstáculos e desafios (exemplos)
- **Bumpers:** pinos que empurram a bola ao tocar.
- **Parede móvel:** barreira que se desloca, mudando o caminho.
- **Zona de gelo:** área com menos atrito.
- **Ímã:** puxa a bola para um ponto.
- **Caçapa que se move:** o alvo muda de lugar.
- **Névoa:** limita a visão da linha de mira. **[AJUSTAR]**

## Efeitos especiais (game feel)
- Tremor de câmera proporcional à força.
- Pausa curta no tempo (hit-stop) quando a bola cai.
- Partículas nas colisões e nas caçapas.
- Rastro atrás da bola branca em alta velocidade.
- Flash ao pontuar.
- Câmera lenta na última bola da fase.
- **Intensidade ajustável em um único lugar.**

## Sensação, visual e som
- **Sensação:** **A DEFINIR** (ex.: seca e satisfatória? caótica e exagerada?).
- **Visual:** **A DEFINIR** (decisão do criador: paleta, formas, estilo).
- **Som:** **A DEFINIR** (escolher os sons à mão, evitar sons genéricos).
- **UI:** mínima. Só o que importa: tacadas restantes, objetivo e perks ativos.

## Escopo
**Versão mínima jogável (oficina):** mesa, bolas, tacada, caçapas, fase com vitória e derrota.

**Depois:** loop roguelike, perks, obstáculos, efeitos, UI, build.

## Riscos
- A tacada não ser divertida (por isso é a primeira coisa a construir).
- Física instável (bolas atravessando paredes, bolas que não param).
- Perks que se combinam de jeitos que quebram o jogo.
- Escopo grande demais: perks e obstáculos demais antes de a base estar sólida.

## Decisões em aberto
1. Nome do jogo.
2. Estilo visual e sensação do jogo.
3. Quantidade de fases por partida.
4. Penalidade da falta.
5. Lista final de perks.
