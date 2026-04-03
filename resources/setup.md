# Setup do Strudel CC

## Comece rápido
A forma mais fácil de usar Strudel é direto no navegador:

1. Abra o Strudel REPL em https://strudel.cc
2. Permita o acesso ao áudio do navegador
3. Cole o código dos exemplos do repositório no editor
4. Use o botão de execução do REPL para ouvir imediatamente

## Passo a passo básico
1. Carregue samples comuns:

```js
samples('github:tidalcycles/dirt-samples')
```

2. Confira os sons disponíveis:

```js
showSounds()
```

3. Ajuste o tempo global:

```js
setcpm(60)
```

4. Crie um padrão simples:

```js
s("bd sd bd sd")
```

## Uso diário
- `samples()` lista os pacotes de samples carregados.
- `showSounds()` mostra os nomes de sons disponíveis.
- Use `setcpm(...)` para definir o ritmo do código.
- Dê nomes curtos a sons e bancos para copiar com facilidade.

## Estrutura de exemplo
O repositório usa a seguinte organização:

- `resources/`: referência e guias rápidos
- `studies/`: exemplos comentados para aprender
- `musics/`: músicas completas e projetos futuros

## Trabalho offline
O foco principal deste repositório é a referência prática, mas o Strudel também tem documentação para uso local:

- Documentação oficial do REPL: https://strudel.cc/technical-manual/repl/
- Repositório oficial do Strudel: https://codeberg.org/uzu/strudel

## Dicas úteis
- Use comentários com `//` para anotar o código.
- Strings entre aspas duplas `"..."` criam padrões em mini-notation.
- Strings simples em aspas simples `'$...'` são usadas para textos e nomes.
- Os exemplos em `studies/` já estão prontos para colocar no REPL.
