# Métodos Quantitativos para Análise Multivariada

Atividades da disciplina **ACH2036 — Métodos Quantitativos para Análise Multivariada**, EACH-USP. Os notebooks documentam a análise exploratória, as decisões de modelagem, os resultados e as limitações de cada estudo.

**Autor** — Aaron Ferraz do Amaral Martins da Silva

## Atividades

| Atividade | Tema | Materiais |
|---|---|---|
| [01](01-First-Activity/) | Regressão linear simples, resíduos e transformações de escala | [Enunciado](01-First-Activity/Ativ1_Enunciado0925.pdf) · [Notebook](01-First-Activity/Analysis.ipynb) · [Dados](01-First-Activity/Datasets/) |
| [02](02-Second-Activity/) | Regressão linear múltipla aplicada a custos médicos | [Enunciado](02-Second-Activity/Ativ2_Enunciado1009.pdf) · [Notebook](02-Second-Activity/Multiple_Linear_Regression_Medical_Costs.ipynb) · [CSV](02-Second-Activity/Dataset/insurance.csv) |
| [03](03-Third-Activity/) | Regressão logística para cancelamento de reservas | [Enunciado](03-Third-Activity/Ativ3_Enunciado1206.pdf) · [Notebook](03-Third-Activity/binary_logistic_regression.ipynb) · [CSV](03-Third-Activity/Dataset/hotel_bookings.csv) |
| [04](04-Fourth-Activity/) | Agrupamento de faixas do Spotify com e sem PCA | [Enunciado](04-Fourth-Activity/Ativ4_Enunciado_20261206.pdf) · [Notebook](04-Fourth-Activity/clustering.ipynb) · [CSV](04-Fourth-Activity/Dataset/spotify_songs.csv) |

### 01 — Regressão linear simples e diagnóstico de resíduos

Três regressões por mínimos quadrados ordinários (MQO) são ajustadas na escala original. O notebook examina dispersões, resumos de ajuste, intervalos de confiança e de predição, resíduos versus ajustados e QQ-plots. Depois, explora raiz quadrada, quadrado e logaritmo decimal em uma ou nas duas variáveis e repete os diagnósticos para os modelos selecionados.

| Conjunto | Relação estudada | Transformação selecionada | R² ajustado original → transformado |
|---|---|---|---:|
| [Treadwear](01-First-Activity/Datasets/treadwear.txt) | Profundidade do sulco do pneu segundo a quilometragem, 9 observações | Logaritmo decimal do sulco | 0,9458 → 0,9919 |
| [Alligators](01-First-Activity/Datasets/alligator.txt) | Peso segundo o comprimento, 25 observações | Logaritmo decimal do peso e do comprimento | 0,8290 → 0,9425 |
| [ConcPatog](01-First-Activity/Datasets/ConcPatog.txt) | Concentração de um protozoário segundo a do outro, 105 observações de efluente tratado | Raiz quadrada das duas concentrações | 0,0862 → 0,2560 |

O R² ajustado descreve o ajuste na escala em que a resposta foi modelada. A presença de zeros limita algumas transformações logarítmicas, e a análise de ConcPatog continua indicando grande dispersão residual. Treadwear e Alligators vêm do material [STAT 501 da Penn State](https://online.stat.psu.edu/stat501/). ConcPatog foi fornecido na disciplina.

### 02 — Regressão linear múltipla e custos médicos

O notebook usa 1.338 registros e seis preditoras: idade, sexo, IMC, número de dependentes, tabagismo e região. A resposta é o logaritmo dos custos. A seleção stepwise bidirecional por AIC reteve os seis termos, com os indicadores de cada variável categórica avaliados em conjunto. [Fonte da base no Kaggle](https://www.kaggle.com/datasets/mirichoi0218/insurance)

- **Ajuste amostral:** R² de **0,7679** e R² ajustado de **0,7666**, na escala logarítmica.
- **Diagnóstico:** Shapiro–Wilk, Breusch–Pagan/Koenker e RESET apontam limitações de normalidade dos resíduos, variância e forma funcional. A análise compara a inferência convencional com erros-padrão robustos HC3 e discute a independência dos erros à luz da documentação disponível.

### 03 — Regressão logística e cancelamento de reservas

A análise parte de 119.390 reservas de dois hotéis portugueses. Após a limpeza, 119.208 registros entram no holdout estratificado 70/30. A seleção retroativa por AIC e o ajuste são feitos dentro do treino. O índice de Youden é calculado em um subconjunto de validação para escolher o limiar. O teste compara as duas regras de classificação para o mesmo modelo. [Fonte da base no Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) · [Artigo que documenta os dados](https://pmc.ncbi.nlm.nih.gov/articles/PMC6297060/)

| Limiar | Sensibilidade | Especificidade | F1 |
|---:|---:|---:|---:|
| 0,5000 | 50,97% | 87,46% | 0,592 |
| 0,4332 | 63,25% | 77,39% | 0,627 |

A **ROC-AUC foi 0,7858** no teste. O limiar calibrado identificou 1.628 cancelamentos adicionais e gerou 2.268 falsos positivos adicionais. Uma análise de sensibilidade manteve linhas idênticas no mesmo grupo da divisão e obteve ROC-AUC de **0,7855**.

### 04 — Agrupamento de músicas e redução de dimensionalidade

O arquivo do Spotify reúne 32.833 registros associados a playlists. A consolidação pelo identificador da faixa e a exclusão de um registro com andamento zero deixam **28.355 faixas** e **nove medidas de áudio**. O pré-processamento contempla análise de assimetria, transformação de Yeo–Johnson quando indicada e padronização. [Fonte e dicionário no TidyTuesday](https://github.com/rfordatascience/tidytuesday/blob/main/data/2020/2020-01-21/readme.md)

O K-Means usa 20 inicializações e avalia de 2 a 10 grupos por cotovelo e silhueta. A comparação usa as mesmas faixas em dois espaços: nove medidas padronizadas e seis componentes principais que preservam **84,50% da variância**. Ambos sugeriram **dois grupos**, com **Índice Rand Ajustado de 0,9551**. Na escala padronizada original, as silhuetas das duas partições foram **0,1511** e **0,1503**, compatíveis com perfis amplos e sobrepostos. A discussão também examina as associações com gêneros das playlists.

## Como executar

Clone o repositório, entre na raiz e crie um ambiente virtual. As análises foram verificadas com Python 3.12. Os notebooks usam caminhos relativos para os dados. Inicie o Jupyter na pasta da atividade que deseja reproduzir.

```bash
git clone https://github.com/AaronFerraz/quantitative-methods-multivariate-analysis.git
cd quantitative-methods-multivariate-analysis
python -m venv .venv
```

Ative o ambiente no PowerShell com `.\.venv\Scripts\Activate.ps1` ou, no macOS e no Linux, com `source .venv/bin/activate`. Depois, instale as bibliotecas usadas nas quatro atividades:

```bash
python -m pip install jupyterlab ipykernel ipython numpy pandas matplotlib seaborn scipy statsmodels scikit-learn
```

Exemplo para a Atividade 4, partindo da raiz do repositório:

```bash
cd 04-Fourth-Activity
python -m jupyterlab clustering.ipynb
```

Para as outras atividades, use a pasta e o arquivo indicados na tabela inicial. Selecione o kernel do ambiente virtual e execute todas as células em ordem. A [lista de dependências da Atividade 1](01-First-Activity/requirements.txt) registra as versões fixadas para aquele notebook.