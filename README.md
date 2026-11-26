# eda-steam

Este repositório contém uma Análise Exploratória de Dados feita em cima de um dataset público contendo dados da
Steam, que no momento de elaboração dessa análise, é a maior plataforma de comércio e consumo de jogos eletrônicos
para computador no mundo.

Esta estudo foi feita para o trabalho final da disciplina de Estatística e Probabilidade do curso de Bacharelado em Ciência da Computação ofertado pela Universidade Federal de Ciência e Inovação do Rio de Janeiro (antigo CEFET/RJ). Além das análises realizadas, foi feita uma modelagem probabilística, na qual a distribuição de algumas variáveis foram comparadas com modelos de distribuição estudados na disciplina com o objetivo de encontrar semelhanças entre as distribuições.

## Principais Resultados

Dentre os resultados observados no recorte utilizado pela análise (2010-2024), destacam-se os seguintes:

- O desvio padrão das notas do Metacritic caiu de 10,09 em 2010 para 5,92 em 2024, com oscilações ao longo do período analisado;

![Gráfico com o comportamento da variância e desvio padrão das notas do Metacritic ao longo do tempo e comparando com as estatísticas globais](img/metacritic_score_var_std_e_globais.png)

- Os 10 gêneros com maiores médias no Metacritic possuem pouca variabilidade para essa estatística, de 72.01 a 74.32 pontos;
- Jogos com conteúdo violento explícito apresentaram maior tempo médio de jogo por parte do público geral, indicando maior engajamento dos jogadores.

![Gráficos com os 10 gêneros com maiores médias no Metacritic e os 10 gêneros com maior média de tempo jogado durante todo o recorte](img/top10_generos_metacritic_e_engajamento.png)

## Requisitos

- Python >= 3.13.2

## Como reproduzir

- Obtenha o arquivo do dataset utilizado (`games_march2025_cleaned.csv`) no site Kaggle (consultar [Créditos](#créditos)) e armazene-o numa pasta `data` na raiz deste repositório;
- Crie um ambiente virtual Python e instale as dependências documentadas em `requirements.txt`;
```bash
# exemplo em bash, comandos exatos podem variar para cada sistema operacional
cd eda-steam
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
- Abra o arquivo `EDA_Steam.ipynb` numa interface com suporte à notebooks Jupyter, escolha o ambiente virtual criado como 
kernel e execute todas as células.

## Autores

[Erick Martins Silva](https://github.com/erickMartinsSilva), [Gabriel Barretto Galdino dos Santos](https://github.com/g20b-cd), [Rafael Penela Grande Ferreira](https://github.com/RafaelPenela)

## Créditos

Artemiy Ermilov, Assol Kubaeva, Artem Pospelov e Arina Nevolina pela criação e disponibilização do dataset no [Kaggle](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset).

