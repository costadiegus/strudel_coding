# Musics

Esta pasta é dedicada a músicas completas e projetos de composição usando Strudel CC.
Aqui serão inseridos exemplos de músicas pensadas para apresentações, workshops e liberações gratuitas.

## Como usar
- Cada arquivo deve conter um projeto completo ou uma ideia musical.
- Inclua comentários em português para explicar as camadas e as decisões sonoras.
- Use `samples(...)`, `note(...)`, `stack(...)` e efeitos para construir as seções.

## Estrutura sugerida
1. Metadados, como autor, título e licença usando comentários:
   ```js
   // @title Minha Música
   // @by Seu Nome
   // @license CC0
   ```
2. Carregamento de samples e bancos:
   ```js
   samples('github:tidalcycles/dirt-samples')
   ```
3. Definição de camadas principais com `stack(...)`.
4. Efeitos e automações com `.lpf(...)`, `.gain(...)`, `.fast(...)`, `.room(...)`.

## Boas práticas
- Use nomes claros para os padrões: `bd`, `sd`, `hh`, `bass`, `lead`.
- Separe camadas em blocos lógicos.
- Teste as transições alterando lentamente parâmetros como `fast` e `gain`.
- Mantenha o código legível para quem for aprender com sua música.

## Futuro
- Adicionar músicas completas em formato `.strudel`
- Manter uma coleção de projetos gratuitos para quem estuda Strudel
- Evoluir com novos samples, sintetizadores e padrões ao longo do tempo
