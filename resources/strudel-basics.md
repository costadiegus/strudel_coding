# Conceitos básicos de Strudel CC

## O que é Strudel
Strudel é uma versão JavaScript do estilo de live coding do Tidal Cycles.
Ele permite escrever música com padrões, sons e efeitos de maneira direta e interativa.

## Estrutura principal
Os padrões de Strudel funcionam assim:

- `s("...")` define um padrão de samples ou bateria
- `note("...")` define uma sequência de notas
- `.s("nome")` escolhe o som ou sintetizador
- `.scale("nome")` define a escala musical
- `.lpf(valor)` aplica um filtro passa-baixa
- `.gain(valor)` controla o volume
- `.fast(valor)` altera a velocidade do padrão
- `.clip(valor)` ajusta distorção ou saturação
- `stack(...)` combina várias camadas em paralelo

## Exemplo básico

```js
s("bd sd bd sd")
  .gain(0.8)

note("0 3 5")
  .s("gm_piano")
  .scale("major")
  .lpf(1200)
```

## Tempo e ciclos
- `setcpm(valor)` define a velocidade global do código.
- Exemplo: `setcpm(60)` roda um ciclo por segundo.
- Exemplo: `setcpm(140/4)` é usado para tempos mais rápidos em dance music.

## Mini-notation
- Strings entre aspas duplas `"..."` são interpretadas como padrões.
- Strings entre aspas simples `'...'` são usadas para nomes e textos literais.
- A mini-notation permite escrever ritmos e notas de forma compacta.

Exemplo de nota com mini-notation:

```js
note("c3 e3 g3 c4")
  .s("sawtooth")
  .lpf(800)
  .room(0.3)
```

## Montando camadas
Combine padrões com `stack(...)` para criar música com várias vozes.

```js
setcpm(140/4)

stack(
  s("bd sd bd*2 sd").gain(0.9),
  note("0 3 5")
    .s("gm_piano")
    .scale("major")
    .lpf(1200)
)
```

## Efeitos comuns
- `.lpf(1200)` diminui o brilho do som
- `.room(0.3)` adiciona ambiência
- `.begin("<0 .25 .5 .75>")` desloca o início do sample
- `.fast(2)` dobra a velocidade do padrão
- `.clip(1)` limita o sinal para dar caráter

## Dicas rápidas
- Use `samples('github:tidalcycles/dirt-samples')` antes de usar samples externos.
- Use `showSounds()` para ver os nomes disponíveis de sons.
- Comente com `//` para explicar ou desativar trechos.
