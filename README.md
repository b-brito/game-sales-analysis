# Análise de Vendas de Jogos: Identificação dos Fatores de Sucesso no Mercado Gamer

## Descrição do Projeto

Este projeto tem como objetivo analisar dados históricos de vendas de videogames para identificar **padrões que determinam o sucesso de um jogo**.

A análise considera variáveis como:
- Plataforma
- Gênero
- Avaliações de usuários e críticos
- Classificação indicativa (ESRB)
- Vendas por região

O contexto de negócio simula uma empresa de e-commerce de jogos (**Ice**) que precisa **planejar campanhas de marketing para 2017**, com base em dados até 2016.

---

## Objetivo

Identificar os principais fatores que influenciam o sucesso de jogos, permitindo:
- Prever tendências de mercado  
- Priorizar plataformas e gêneros mais lucrativos  
- Apoiar decisões estratégicas de marketing  

---

## Dados

O dataset contém informações de jogos até 2016, incluindo:

- Nome do jogo  
- Plataforma  
- Ano de lançamento  
- Gênero  
- Vendas por região (NA, EU, JP, Outros)  
- Avaliações de críticos e usuários  
- Classificação ESRB  

Foi criada uma variável adicional:
- **Vendas Globais** (soma de todas as regiões)

---

## Metodologia

### 1. Preparação dos dados
- Padronização dos nomes das colunas  
- Conversão de tipos de dados  
- Tratamento de valores ausentes  
- Tratamento de valores “TBD”  
- Criação da variável de vendas globais  

### 2. Análise Exploratória (EDA)
- Evolução do número de jogos por ano  
- Ciclo de vida das plataformas  
- Identificação de plataformas em crescimento/queda  
- Distribuição de vendas por plataforma (boxplots)  
- Análise por gênero  

### 3. Análise de influência
- Relação entre avaliações (usuários/críticos) e vendas  
- Correlação entre score e desempenho comercial  
- Comparação entre plataformas  

### 4. Análise por região
- Top plataformas por região (NA, EU, JP)  
- Preferências de gênero por região  
- Impacto da classificação ESRB nas vendas  

### 5. Testes estatísticos
- Teste de hipóteses com nível de significância definido  
- Comparações realizadas:
  - Xbox One vs PC (avaliação de usuários)  
  - Action vs Sports (avaliação de usuários)  

---

## Resultados

- Plataformas possuem **ciclo de vida claro**, com surgimento e declínio ao longo dos anos  
- Algumas plataformas dominam vendas em períodos específicos  
- **Gênero (tipo de jogo) influencia fortemente o desempenho comercial**  
- Avaliações de críticos possuem **correlação mais relevante com vendas** do que avaliações de usuários  
- Existem diferenças significativas de preferência entre regiões (NA, EU, JP)  
- Testes estatísticos confirmaram diferenças relevantes entre grupos analisados  

---

## Insights de Negócio

- Focar em plataformas em crescimento aumenta probabilidade de sucesso comercial  
- Gêneros como **Action** tendem a apresentar maior volume de vendas  
- Estratégias devem ser **regionalizadas** (preferências variam bastante)  
- Avaliações críticas podem ser um indicador importante para previsão de sucesso  
- Classificação ESRB pode impactar vendas dependendo da região  

---

## Ferramentas Utilizadas

- Python  
  - pandas  
  - numpy  
- Visualização  
  - matplotlib  
  - seaborn  
- Estatística  
  - scipy  

---

## O que foi aprendido

- Limpeza e preparação de dados reais  
- Análise exploratória estruturada (EDA)  
- Interpretação de distribuições e boxplots  
- Análise de correlação  
- Aplicação de testes de hipóteses  
- Construção de insights orientados a negócio  
- Comunicação de resultados com dados  

---

## Autor

Bruno Brito