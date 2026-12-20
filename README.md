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

- [Mandante:     49.6,
Empate:       26.4,
Visitante:    24.0]
- [2003:    2.89,
2004:    2.78,
2005:   3.13,
2006:    2.71,
2007:    2.76,
2008:    2.72,
2009:    2.88,
2010:    2.57,
2011:    2.68,
2012:    2.47,
2013:    2.46,
2014:    2.26,
2015:    2.36,
2016:    2.41,
2017:    2.43,
2018:    2.18,
2019:    2.31,
2020:    2.44,
2021:    2.30,
2022:    2.38,
2023:    2.49,
2024:    2.44, Média de gols por ano]
- [Internacional, Gremio, Palmeiras, são Paulo, Santos, Atletico PR, Atletico Mg, Flamengo, Corinthians, cruzeiros, se mostraram como os melhores mandantes!]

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
