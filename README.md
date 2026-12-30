# Análise do Campeonato Brasileiro (2003-2024)
[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/matheusfrazao04tech/analise-brasileirao/blob/main/analise_brasileirao.ipynb)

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

**Vantagem de jogar em casa.** O mandante venceu **49,6%** das partidas, contra **24,0%** do visitante e **26,4%** de empates.

**Média de gols por ano.** O torneio apresentou uma queda clara desde o início dos pontos corridos — saiu do pico de **3,13 gols/jogo (2005)** para patamares abaixo de 2,50 na última década (mínima de **2,18 em 2018**, chegando a **2,44 em 2024**).

![Resultados das partidas](images/brasileirao_resultados.png)
![Média de gols por ano](images/brasileirao_gols_por_ano.png)

**Melhores mandantes.** Entre os clubes com melhor aproveitamento em casa no período estão **Internacional, Grêmio, Palmeiras, São Paulo, Santos, Athletico-PR, Atlético-MG, Flamengo, Corinthians e Cruzeiro**.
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
