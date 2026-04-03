# Comandos úteis em Strudel CC

## Carregar samples
- `samples('github:tidalcycles/dirt-samples')`
  - carrega o banco oficial de samples usados em muitos exemplos.
- `samples('github:sonic-pi-net/sonic-pi')`
  - carrega outros pacotes de som compatíveis.
- `samples({ kick: 'etc/samples/bd_haus.wav' }, 'https://...')`
  - carrega um sample específico a partir de uma URL.

## Consultar sons disponíveis
- `samples()`
  - mostra os pacotes de samples atualmente carregados.
- `showSounds()`
  - lista os nomes de sons e instrumentos que o Strudel conhece no momento.

## Comandos básicos de uso
- `setcpm(valor)`
  - controla o tempo global da sessão.
- `s("bd sd bd sd")`
  - cria um padrão de bateria ou sample.
- `note("0 3 5")`
  - cria uma sequência de notas para sintetizadores ou instrumentos.

## Exemplo prático
```js
setcpm(60)
samples('github:tidalcycles/dirt-samples')
showSounds()

s("bd sd bd sd")
  .gain(0.8)

note("0 3 5")
  .s('gm_piano')
  .scale('major')
  .lpf(1200)
```

## Dica rápida
Use `showSounds()` sempre que quiser saber o nome exato do som que vai usar em `.s(...)`.
