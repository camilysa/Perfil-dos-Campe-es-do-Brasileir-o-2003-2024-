# 📊 Análise de Dados: Perfil dos Campeões do Brasileirão (2003 – 2024)

Este projeto realiza uma Análise Exploratória de Dados (EDA) sobre as 22 edições da era dos pontos corridos do Campeonato Brasileiro de Futebol (2003 a 2024). O objetivo principal é extrair métricas e padrões estatísticos que definem a campanha de uma equipe campeã.

---

## 🛠️ Tecnologias e Ferramentas
* **Linguagem:** Python
* **Biblioteca Principal:** Pandas
* **IDE / Ambiente:** VS Code (Jupyter Notebook)
* **Fonte dos Dados:** Kaggle (Histórico do Brasileirão)

---

## 📈 Principais Insights Extraídos

### 1. O Benchmark de um Campeão
Analisando a métrica geral dos campeões (`df_campeoes.describe()`), os dados mostram o seguinte perfil médio para conquistar o título:
* **Taxa de Vitórias:** ~59,52%
* **Média de Gols Marcados:** 1,75 por partida
* **Média de Gols Sofridos:** 0,93 por partida
* **Pontuação Média:** ~78,6 pontos (em edições de 38 jogos)

### 2. Maiores Campeões da Era Analisada
Groupby e ordenação revelam o ranking de títulos no período de 2003 a 2024:
* 🥇 **Corinthians:** 4 títulos
* 🥇 **Palmeiras:** 4 títulos
* 🥈 **São Paulo, Flamengo e Cruzeiro:** 3 títulos cada

### 3. Anomalias Estatísticas e Destaques Históricos
* 💥 **Melhor Ataque & Maior % de Vitórias:** **Flamengo (2019)**  
  * Aproveitamento de **73,68% de vitórias** (28 vitórias em 38 jogos).
  * Média de **2,26 gols marcados por jogo** (86 gols no total).
* 🛡️ **Melhor Defesa da História:** **São Paulo (2007)**  
  * Apenas 19 gols sofridos em 38 jogos.
  * Média impressionante de **0,50 gol sofrido por jogo**.

---

## 💻 Estrutura do Código e Métodos Utilizados

* **Engenharia de Recursos (Feature Engineering):**
  ```python
  df['percentual_vitorias'] = (df['won'] / df['played']) * 100
  df['media_gols_marcados'] = (df['goals'] / df['played'])
  df['media_gols_sofridos'] = (df['goals_taken'] / df['played'])
