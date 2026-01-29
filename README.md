# Traffic Fatality Forecasting in Maringá-PR (Brazil)
This project applies advanced Time Series Analysis techniques to model and forecast traffic fatalities in the city of Maringá, Paraná (Brazil). The study compares classical approaches (ARIMA vs. Exponential Smoothing) and validates the results using unseen real-world data from 2025.

---

## 1. Business Problem
Traffic accidents (crashes) represent a significant public health and urban planning challenge. The high monthly variability of fatalities makes resource allocation and prevention campaigns difficult to manage.

**The goal of this project is to build a predictive model capable of estimating average risk and future fatalities**, distinguishing between real trends and random oscillations (noise).

## 2. Context
The dataset consists of the monthly registry of traffic deaths in Maringá. A preliminary visual analysis identified two distinct regimes:

1. **2009 to 2015:** A clear downward trend.
2. **2015 to Present:** A period of stability with homogeneous variance.

*Figure 1: Historical series of fatalities.*

## 3. Analysis Assumptions
To ensure statistical robustness, the following assumptions were made and validated:

* **Stationarity:** The *Augmented Dickey-Fuller (ADF)* test returned p < 0.05, indicating the series is statistically stationary (constant mean and variance over time).
* **Temporal Independence:** Autocorrelation functions (ACF/PACF) showed instant decay, suggesting behavior close to *White Noise*.
* **Normality (Post-transformation):** Initially, residuals were not normal. A Box-Cox transformation was applied to stabilize variance.

## 4. Solution Strategy
The approach followed the **Box-Jenkins** methodology, comprising:

1. **Exploratory Data Analysis (EDA):** Series decomposition and unit root tests.
2. **Modeling:** Testing candidate models.
* *Auto ARIMA* suggested an **ARIMA(0,1,1)**.
* *Simple Exponential Smoothing (SES)*.


3. **Refinement:** Application of **Box-Cox Transformation** (\lambda \approx 0.183) to correct residual non-normality and heteroscedasticity.
4. **Evaluation:** Metric comparison (RMSE, MAE) and Cross-Validation (*Rolling Forecast*).
5. **The Fire Test:** Validation using real data from January to November 2025 (data not seen during training).

## 5. Insights* 
**Dominant Randomness:** Correlation analysis showed that the immediate past has little influence on the future. This indicates that traffic fatalities in Maringá have a strong stochastic component (unpredictable human factor).
* **ARIMA vs. SES:** The algorithm suggested a Moving Average (MA) term of \theta_1 \approx -0.92. In practice, this corrects the previous step's error very similarly to Exponential Smoothing.
* **Residual Diagnosis:** After the Box-Cox transformation, Shapiro-Wilk and Jarque-Bera tests confirmed that residuals behave as **Gaussian White Noise**, validating the model's confidence intervals.

## 6. ResultsThe 
**Simple Exponential Smoothing (SES)** model was selected as the winner, outperforming ARIMA based on the **Principle of Parsimony** (similar metrics, lower complexity).

### Performance Comparison (Test Data)

| Model | RMSE | MAE |

| --- | --- | --- |

| ARIMA(0,1,1) | 1.9137 | 1.6856 |

| **SES (Champion)** | **1.9118** | **1.6839** |

### The "Final Battle": SES vs. Random Walk (2025 Real Data)
When confronting the model with 2025 data, SES proved superior to the naive model (*Random Walk*).

* **Random Walk:** Reacts "nervously" to peaks, missing the subsequent forecast.
* **SES:** Smooths out extreme events, correctly treating them as noise and maintaining the average risk estimate.

*Figure: Forecast with 95% confidence intervals (bias-adjusted).*

**Conclusion:** The final model is robust for estimating the city's risk level without being misled by random monthly fluctuations.

## 7. Next Steps
To evolve this project and capture long-term dynamics, the next development cycle will focus on:

* [ ] **Adding Drift:** Implementing a *drift* term in the model to verify and capture subtle long-term trends (secular growth or decline) that a fixed mean might miss.
* [ ] **Exogenous Variables:** Testing the inclusion of variables such as rainfall or vehicle fleet size (SARIMAX).

**Author:** [Ellen Souto]
*Tme Series and Dynamic Learning Seminar*



---
# Forecasting de Sinistros de Trânsito em Maringá-PR
Este projeto aplica técnicas avançadas de análise de Séries Temporais para modelar e prever a ocorrência de óbitos no trânsito na cidade de Maringá, Paraná. O estudo compara abordagens clássicas (ARIMA vs. Suavização Exponencial) e valida os resultados com dados inéditos de 2025.

---

## 1. Problema de NegócioOs acidentes de trânsito (sinistros) representam um desafio de saúde pública e planejamento urbano. A alta variabilidade mensal dos óbitos dificulta a alocação de recursos e campanhas de prevenção.
**O objetivo deste projeto é construir um modelo preditivo capaz de estimar o risco médio e o número de fatalidades futuras**, permitindo diferenciar o que é uma tendência real do que é apenas oscilação aleatória (ruído).

## 2. Contexto: A base de dados consiste no registro mensal de mortes no trânsito em Maringá. A análise visual preliminar identificou dois regimes distintos:

1. **2009 a 2015:** Uma tendência clara de decrescimento.
2. **2015 ao Presente:** Um período de estabilidade com variância homogênea.

*Figura 1: Série histórica de fatalidades.*

## 3. Premissas da Análise: Para garantir a robustez estatística, assumimos e validamos as seguintes premissas:

* **Estacionariedade:** O teste *Augmented Dickey-Fuller (ADF)* retornou p < 0.05, indicando que a série é estatisticamente estacionária (média e variância constantes no tempo).
* **Independência Temporal:** As funções de Autocorrelação (FAC/FACP) apresentaram decaimento instantâneo, sugerindo um comportamento próximo ao Ruído Branco (*White Noise*).
* **Normalidade (Pós-transformação):** Inicialmente, os resíduos não eram normais. Foi necessário aplicar uma transformação para estabilizar a variância.

## 4. Estratégia da Solução: A abordagem seguiu a metodologia **Box-Jenkins**, compreendendo:

1. **Análise Exploratória:** Decomposição da série e testes de raiz unitária.
2. **Modelagem:** Teste de modelos candidatos.
* *Auto ARIMA* sugeriu um **ARIMA(0,1,1)**.
* *Suavização Exponencial Simples (SES)*.


3. **Refinamento:** Aplicação da **Transformação de Box-Cox** (\lambda \approx 0.183) para corrigir a não-normalidade e heterocedasticidade dos resíduos.
4. **Avaliação:** Comparação de métricas (RMSE, MAE) e validação cruzada (*Rolling Forecast*).
5. **Teste de Fogo:** Validação com dados reais de Janeiro a Novembro de 2025 (dados não vistos no treino).

## 5. Insights da Análise*
**Aleatoriedade Dominante:** A análise de correlação mostrou que o passado imediato tem pouca influência no futuro. Isso indica que os sinistros em Maringá possuem uma forte componente estocástica (fator humano imprevisível).
* **ARIMA vs. SES:** O algoritmo sugeriu um termo de Média Móvel (MA) de \theta_1 \approx -0.92. Na prática, isso corrige o erro do passo anterior de forma muito similar à Suavização Exponencial.
* **Diagnóstico de Resíduos:** Após a transformação Box-Cox, os testes de Shapiro-Wilk e Jarque-Bera confirmaram que os resíduos se comportam como **Ruído Branco Gaussiano**, validando os intervalos de confiança do modelo.

## 6. Resultados
O modelo de **Suavização Exponencial Simples (SES)** foi o vencedor, superando o ARIMA pelo **Princípio da Parcimônia** (métricas similares, menor complexidade).

### Comparativo de Performance (Dados de Teste)| Modelo | RMSE | MAE |
| --- | --- | --- |
| ARIMA(0,1,1) | 1.9137 | 1.6856 |
| **SES (Campeão)** | **1.9118** | **1.6839** |

### A "Batalha Final": SES vs. Random Walk (Dados Reais de 2025)
Ao confrontar o modelo com dados de 2025, o SES provou ser superior ao modelo ingênuo (*Random Walk*).

* **Random Walk:** Reage de forma "nervosa" aos picos, errando a previsão seguinte.
* **SES:** Suaviza os eventos extremos, tratando-os corretamente como ruído e mantendo a estimativa do risco médio.

*Figura: Previsão com intervalos de confiança de 95% (ajustados por viés).*

**Conclusão:** O modelo final é robusto para estimar o patamar de risco da cidade, não sendo enganado por flutuações mensais aleatórias.

## 7. Próximos PassosPara evoluir este projeto e capturar dinâmicas de longo prazo, o próximo ciclo de desenvolvimento focará em:

* [ ] **Adicionar Drift:** Implementar um termo de *drift* (deriva) no modelo para verificar e capturar tendências sutis de longo prazo (crescimento ou decrescimento secular) que a média fixa pode não estar detectando.
* [ ] **Variáveis Exógenas:** Testar a inclusão de variáveis como precipitação pluviométrica ou frota de veículos (SARIMAX).

**Autor:** [Ellen Souto]
*Seminário de Séries Temporais e Aprendizado Dinâmico*
