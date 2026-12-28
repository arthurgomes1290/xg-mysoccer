# xG My Soccer

Modelo de gols esperados (xG) treinado com dados profissionais e aplicado
às minhas peladas.

## O que é xG?

É a chance de um chute virar gol, de 0 a 1. Um chute com xG de 0,25
viraria gol cerca de 1 vez a cada 4.

## Como vai funcionar

1. O modelo aprende com chutes de jogos profissionais.
2. Eu anoto os chutes das minhas peladas: posição, pé ou cabeça e resultado.
3. O modelo estima a chance de gol de cada chute.

## Etapas

- [ ] Explorar os chutes de um jogo
- [ ] Baixar os chutes de uma temporada
- [ ] Calcular distância e ângulo até o gol
- [ ] Treinar o modelo
- [ ] Comparar com o xG da StatsBomb
- [ ] Aplicar nas peladas

## Limitações

O modelo aprende com profissionais. Na pelada, o nível dos jogadores e o
tamanho do campo e do gol são diferentes, então os valores são aproximados.

## Dados

Dados fornecidos pela StatsBomb:
[StatsBomb Open Data](https://github.com/statsbomb/open-data).
