# Análise do Campeonato Brasileiro (2003-2024)

Análise exploratória dos resultados do Brasileirão Série A com Python e Pandas.

## Perguntas

- Existe vantagem de jogar em casa?
- A média de gols por partida mudou ao longo dos anos?
- Quais times têm o melhor aproveitamento como mandantes?

## Dados

- Fonte: [Brasileirao_Dataset](https://github.com/adaoduque/Brasileirao_Dataset) (arquivo `campeonato-brasileiro-full.csv`)
- Período: 2003 a 2024
- Colunas usadas: data, mandante, visitante e placar de cada lado

O notebook carrega o arquivo direto do GitHub, então não é preciso baixar nada.

## Principais resultados

- [PREENCHER: % de vitórias do mandante, empates e vitórias do visitante, com os números do seu notebook]
- [PREENCHER: o que aconteceu com a média de gols por partida ao longo dos anos]
- [PREENCHER: os times com melhor aproveitamento em casa (considerando só times com pelo menos 100 jogos como mandante)]

## Limitações

- As colunas de formação e técnico têm muitos valores vazios nos anos mais antigos, por isso não foram usadas
- A análise é descritiva: mostra o que aconteceu, não explica por quê

## Tecnologias

Python, Pandas, Matplotlib, Seaborn

## Como rodar

Abra o notebook no Google Colab, ou localmente:

```bash
pip install -r requirements.txt
jupyter notebook
```
