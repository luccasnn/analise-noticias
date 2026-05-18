# 📰 Scraper de Notícias em Alta

Coleta automática de notícias em tempo real via API, com análise de fontes, volume por dia e horários de pico de publicação.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luccasnn/scraper-noticias/blob/main/scraper_noticias.ipynb)

## Como foi feito

Diferente dos projetos anteriores que usavam datasets prontos, aqui os dados são coletados em tempo real diretamente da [NewsAPI](https://newsapi.org) — uma API gratuita que agrega notícias de centenas de fontes como Terra, G1, BBC e Reuters. A cada execução o notebook busca as notícias mais recentes dos últimos 7 dias, transforma o JSON retornado em um DataFrame estruturado, salva em CSV e gera os gráficos automaticamente.

## Base de dados

Dados coletados em tempo real via [NewsAPI](https://newsapi.org) com as seguintes variáveis:

| Coluna | Descrição |
|---|---|
| titulo | Título da notícia |
| fonte | Veículo que publicou |
| data | Data de publicação |
| hora | Horário de publicação |
| descricao | Resumo da notícia |
| url | Link para a notícia completa |

## Tecnologias

- Python 3
- requests — consumo da API REST
- pandas — estruturação e exportação dos dados em CSV
- matplotlib — geração dos gráficos de análise

## O que os gráficos mostram

- **Top 10 fontes** — Terra e EdiValdoBrito dominaram as publicações sobre tecnologia
- **Volume por dia** — variação no número de notícias publicadas ao longo da semana
- **Horários de pico** — concentração de publicações às 11h, 17h e 23h, coincidindo com os principais momentos de acesso dos leitores
- **Proporção das top 5 fontes** — distribuição percentual entre os maiores veículos

## Como rodar

1. Crie uma conta gratuita em [newsapi.org](https://newsapi.org) e copie sua chave de API
2. Clique no badge **Open in Colab** acima
3. Substitua `sua_chave_aqui` pela sua chave na primeira célula
4. Vá em `Runtime > Run all`

## Resultado

![Análise de Notícias](noticias_analise.png)
