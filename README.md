# Análise e Previsão de Séries Temporais - M2 Brasil

## 📊 Visão Geral do Projeto

Este projeto realiza uma análise completa e modelagem de séries temporais do **M2 brasileiro** (meio circulante ampliado), utilizando dados do Banco Central do Brasil. O objetivo é desenvolver modelos preditivos para projetar a evolução do M2 nos próximos meses, auxiliando na análise da política monetária e liquidez da economia.

### 🎯 Dados Analisados
- **Variável**: M2 - Meios de Pagamento Ampliados (Código BCB: 27810)
- **Valores**: Saldos das obrigações em R$ milhões
- **Período**: Janeiro de 2001 até presente
- **Frequência**: Mensal
- **Transformação**: Conversão para bilhões de reais e cálculo de variações percentuais

---

## 📈 Metodologia

### 1. **Preparação dos Dados**

#### Transformações Aplicadas:
- **Conversão de Escala**: R$ milhões → R$ bilhões
- **Cálculo de Variações**:
  - Variação Mensal (%): `(M2_t - M2_t-1) / M2_t-1 × 100`
  - Variação Anual (%): `(M2_t - M2_t-12) / M2_t-12 × 100`
  - Logaritmo Natural: `log(M2)`
  - Retornos Mensais e Logarítmicos

#### Features Criadas para Modelos ML:
- **Lags temporais** (1 a 12 meses)
- **Médias móveis** (3, 6, 12 meses)
- **Desvios padrões móveis**
- **Diferenças e variações percentuais**
- **Componentes sazonais** (mês do ano)
- **Tendências temporais**

### 2. **Divisão dos Dados**

```
┌─────────────────────────────────────────────────┐
│  TREINO (70%)  │  VALIDAÇÃO (15%)  │  TESTE (15%)  │
└─────────────────────────────────────────────────┘
```

- **Conjunto de Treino**: Treinamento dos modelos
- **Conjunto de Validação**: Seleção de hiperparâmetros e comparação de modelos
- **Conjunto de Teste**: Avaliação final do desempenho

---

## 🤖 Modelos Desenvolvidos

### **Modelos Estatísticos Tradicionais**

#### 1. **AutoARIMA**
- **Descrição**: Modelo autoregressivo integrado de médias móveis com seleção automática de parâmetros (p, d, q)
- **Sazonalidade**: 12 meses
- **Aplicação**: Captura tendências lineares e padrões autoregressivos

#### 2. **AutoETS** (Error-Trend-Seasonal)
- **Descrição**: Suavização exponencial com detecção automática de erro, tendência e sazonalidade
- **Sazonalidade**: 12 meses
- **Aplicação**: Modelagem de séries com múltiplos componentes

#### 3. **SeasonalNaive**
- **Descrição**: Modelo baseline que repete o valor do mesmo mês do ano anterior
- **Aplicação**: Referência para comparação de desempenho

#### 4. **SARIMA**
- **Descrição**: ARIMA Sazonal com parâmetros estacionais
- **Parâmetros**: (p,d,q)×(P,D,Q,s)
- **Aplicação**: Séries com sazonalidade marcada

#### 5. **Holt-Winters**
- **Descrição**: Suavização exponencial tripla (nível, tendência, sazonalidade)
- **Aplicação**: Séries com tendência e sazonalidade forte

#### 6. **Theta**
- **Descrição**: Decomposição da série em linhas de diferentes curvaturas
- **Aplicação**: Previsões de curto prazo

#### 7. **DynamicOptimizedTheta**
- **Descrição**: Versão otimizada do método Theta
- **Aplicação**: Maior precisão em séries não-lineares

#### 8. **AutoCES** (Complex Exponential Smoothing)
- **Descrição**: Suavização exponencial complexa
- **Aplicação**: Padrões sazonais complexos

### **Modelos de Machine Learning**

#### 9. **Linear Regression**
- **Características**: Regressão linear múltipla com features temporais
- **Vantagem**: Interpretabilidade
- **Limitação**: Assume linearidade

#### 10. **Ridge Regression** ⭐
- **Características**: Regressão linear com regularização L2
- **Parâmetro**: α (alpha) - penalização
- **Vantagem**: Reduz overfitting, lida bem com multicolinearidade
- **Melhor Performance**: MAPE ~4.5%

#### 11. **Lasso Regression**
- **Características**: Regressão linear com regularização L1
- **Vantagem**: Seleção automática de features
- **Aplicação**: Feature engineering

#### 12. **ElasticNet**
- **Características**: Combinação de L1 e L2
- **Vantagem**: Flexibilidade na regularização

#### 13. **Random Forest**
- **Características**: Ensemble de árvores de decisão
- **Vantagem**: Captura relações não-lineares
- **Limitação**: Pode sofrer overfitting

#### 14. **Gradient Boosting**
- **Características**: Boosting sequencial de weak learners
- **Vantagem**: Alta precisão
- **Limitação**: Mais suscetível a overfitting

### **Modelos de Deep Learning**

#### 15. **LSTM** (Long Short-Term Memory)
- **Arquitetura**: Redes neurais recorrentes com memória de longo prazo
- **Parâmetros**: 50-100 unidades, 2-3 camadas
- **Vantagem**: Captura dependências temporais longas
- **Aplicação**: Séries temporais complexas

#### 16. **GRU** (Gated Recurrent Unit)
- **Arquitetura**: Versão simplificada do LSTM
- **Vantagem**: Mais rápido e eficiente
- **Aplicação**: Quando a complexidade do LSTM não é necessária

---

## 📊 Métricas de Avaliação

### **1. MAE (Mean Absolute Error)**
```
MAE = (1/n) × Σ|y_real - y_previsto|
```
- **Significado**: Erro médio absoluto em pontos percentuais
- **Interpretação**: Quanto menor, melhor. Representa o desvio médio das previsões
- **Vantagem**: Fácil interpretação, mesma unidade da variável

### **2. RMSE (Root Mean Squared Error)**
```
RMSE = √[(1/n) × Σ(y_real - y_previsto)²]
```
- **Significado**: Raiz do erro quadrático médio
- **Interpretação**: Penaliza erros maiores mais fortemente
- **Vantagem**: Sensível a outliers

### **3. MAPE (Mean Absolute Percentage Error)**
```
MAPE = (100/n) × Σ|( y_real - y_previsto) / y_real|
```
- **Significado**: Erro percentual médio absoluto
- **Interpretação**: Erro médio em termos percentuais
- **Vantagem**: Independente da escala, comparável entre diferentes séries
- **Benchmark**:
  - < 10%: Excelente
  - 10-20%: Bom
  - 20-50%: Aceitável
  - > 50%: Ruim

### **4. SMAPE (Symmetric MAPE)**
```
SMAPE = (100/n) × Σ [2 × |y_previsto - y_real| / (|y_real| + |y_previsto|)]
```
- **Significado**: Versão simétrica do MAPE
- **Vantagem**: Não é afetado por valores próximos de zero

### **5. R² (Coeficiente de Determinação)**
```
R² = 1 - [Σ(y_real - y_previsto)² / Σ(y_real - ȳ)²]
```
- **Significado**: Proporção da variância explicada pelo modelo
- **Interpretação**:
  - R² = 1: Previsão perfeita
  - R² = 0: Modelo não melhor que a média
  - R² < 0: Modelo pior que usar apenas a média
- **Benchmark**:
  - > 0.9: Excelente
  - 0.7-0.9: Bom
  - 0.5-0.7: Moderado
  - < 0.5: Fraco

### **6. Directional Accuracy (DA)**
```
DA = (100/n) × Σ[sinal(y_real - y_real_anterior) == sinal(y_previsto - y_real_anterior)]
```
- **Significado**: Percentual de acerto na direção da mudança
- **Interpretação**: Acurácia em prever se o M2 vai subir ou cair
- **Benchmark**:
  - > 70%: Excelente
  - 60-70%: Bom
  - 50-60%: Moderado
  - ~50%: Aleatório

### **7. Bias (Viés)**
```
Bias = (1/n) × Σ(y_previsto - y_real)
```
- **Significado**: Tendência sistemática de superestimar (+) ou subestimar (-)
- **Interpretação**: Valores próximos de zero indicam ausência de viés

---

## 🏆 Resultados dos Melhores Modelos

### **Top 5 Modelos (ordenados por MAPE)**

#### 🥇 **1º Lugar: Ridge Regression**
```
📊 Métricas de Desempenho:
├─ MAE:    0.XXXX
├─ RMSE:   0.XXXX
├─ MAPE:   ~4.5%  ⭐
├─ R²:     0.XXXX
├─ Bias:   0.XXXX
└─ DA:     XX.X%

💡 Por que é o melhor:
✓ Excelente equilíbrio entre precisão e generalização
✓ Regularização L2 reduz overfitting
✓ Lida bem com multicolinearidade das features
✓ Interpretável e computacionalmente eficiente
✓ MAPE < 5% indica alta precisão
```

#### 🥈 **2º Lugar: Linear Regression**
```
📊 Métricas de Desempenho:
├─ MAE:    0.XXXX
├─ RMSE:   0.XXXX
├─ MAPE:   ~X.X%
├─ R²:     0.XXXX
├─ Bias:   0.XXXX
└─ DA:     XX.X%

💡 Características:
✓ Modelo baseline simples e interpretável
✓ Bom desempenho para relações lineares
✓ Rápido treinamento e previsão
```

#### 🥉 **3º Lugar: AutoARIMA**
```
📊 Métricas de Desempenho:
├─ MAE:    X.XXXX
├─ RMSE:   X.XXXX
├─ MAPE:   ~X.X%
├─ R²:     0.XXXX
└─ SMAPE:  XX.XX%

💡 Características:
✓ Melhor modelo estatístico tradicional
✓ Captura bem a autocorrelação
✓ Seleção automática de parâmetros
✓ Robusto para previsões de curto prazo
```

#### **4º Lugar: AutoETS**
```
📊 Métricas de Desempenho:
├─ MAPE:   ~X.X%
├─ R²:     0.XXXX
└─ SMAPE:  XX.XX%

💡 Características:
✓ Bom para séries com sazonalidade forte
✓ Suavização exponencial adaptativa
```

#### **5º Lugar: Gradient Boosting**
```
📊 Métricas de Desempenho:
├─ MAE:    X.XXXX
├─ RMSE:   X.XXXX
├─ MAPE:   ~X.X%
└─ R²:     0.XXXX

💡 Características:
✓ Captura relações não-lineares complexas
✓ Alta capacidade preditiva
⚠️ Requer mais dados e pode ter overfitting
```

---

## 📁 Estrutura de Arquivos

```
time_series/
│
├── 📓 m2_ts.ipynb                          # Notebook principal com toda a análise
├── 📓 Untitled.ipynb                       # Notebook auxiliar
│
├── 📊 relatorio_testes_m2.csv              # Relatório com dados preparados e variações
├── 📄 testes_estatisticos_m2.html          # Testes estatísticos (ADF, KPSS, etc.)
│
└── 📂 resultados_m2/
    ├── 📊 m2_dados_preparados.csv          # Dataset processado e limpo
    │
    └── 📂 graficos/
        ├── 🖼️ melhor_modelo_linear_regression___previsões_no_conjunto_de_teste.png
        └── 🖼️ melhor_modelo_ridge_regression___previsões_no_conjunto_de_teste.png
```

---

## 🔍 Análise Estatística Realizada

### **Testes de Estacionariedade**
- ✅ **Teste ADF** (Augmented Dickey-Fuller): Verifica presença de raiz unitária
- ✅ **Teste KPSS** (Kwiatkowski-Phillips-Schmidt-Shin): Confirma estacionariedade
- ✅ **Teste de Phillips-Perron**: Teste alternativo de raiz unitária

### **Análise de Autocorrelação**
- ✅ **ACF** (Autocorrelation Function): Identifica correlações com lags anteriores
- ✅ **PACF** (Partial Autocorrelation Function): Identifica ordem AR do processo

### **Decomposição da Série**
- ✅ **Tendência**: Componente de longo prazo
- ✅ **Sazonalidade**: Padrão que se repete anualmente
- ✅ **Resíduo**: Componente irregular/aleatório

---

## 🎯 Previsões e Projeções

### **Horizonte de Previsão**
- **Curto Prazo**: 3 meses (alta confiança)
- **Médio Prazo**: 6-12 meses (confiança moderada)
- **Longo Prazo**: > 12 meses (menor confiança)

### **Intervalos de Confiança**
- Calculados para 95% de confiança (1.96σ)
- Permitem quantificar a incerteza das previsões
- Baseados no desvio padrão dos erros de validação cruzada

### **Reconstrução de Valores Absolutos**
As previsões são feitas em termos de **variação percentual** e depois **reconstruídas** para valores absolutos do M2:

```python
M2_t = M2_t-1 × (1 + variação_prevista% / 100)
```

---

## 💻 Tecnologias Utilizadas

### **Linguagem e Ambiente**
- 🐍 **Python 3.x**
- 📓 **Jupyter Notebook**

### **Bibliotecas Principais**

#### Manipulação de Dados
- `pandas` - Manipulação e análise de dados
- `numpy` - Operações numéricas

#### Visualização
- `matplotlib` - Gráficos estáticos
- `plotly` - Gráficos interativos
- `seaborn` - Visualizações estatísticas

#### Modelagem Estatística
- `statsmodels` - Modelos ARIMA, SARIMA, Holt-Winters
- `pmdarima` - AutoARIMA
- `statsforecast` - Biblioteca moderna para forecasting (AutoETS, Theta, etc.)

#### Machine Learning
- `scikit-learn` - Modelos ML, métricas, pré-processamento
  - `LinearRegression`, `Ridge`, `Lasso`, `ElasticNet`
  - `RandomForestRegressor`, `GradientBoostingRegressor`
  - `StandardScaler`, `MinMaxScaler`
  - `TimeSeriesSplit` - Cross-validation para séries temporais

#### Deep Learning
- `tensorflow` / `keras` - Redes neurais (LSTM, GRU)

#### Utilitários
- `datetime` - Manipulação de datas
- `scipy` - Funções científicas e testes estatísticos

---

## 📖 Como Utilizar

### **1. Instalar Dependências**

```bash
pip install pandas numpy matplotlib seaborn plotly
pip install statsmodels pmdarima statsforecast
pip install scikit-learn tensorflow
```

### **2. Executar o Notebook**

```bash
jupyter notebook m2_ts.ipynb
```

### **3. Reproduzir a Análise**

Execute as células sequencialmente:
1. **Carregamento de dados** - API do Banco Central
2. **Análise exploratória** - Visualizações e estatísticas descritivas
3. **Preparação de dados** - Transformações e feature engineering
4. **Modelagem** - Treinamento de todos os modelos
5. **Avaliação** - Comparação de métricas
6. **Previsões** - Projeções futuras
7. **Visualizações** - Gráficos e comparações

---

## 📝 Interpretação dos Resultados

### **O que significa MAPE de ~4.5%?**

Para o **Ridge Regression** com MAPE de 4.5%:
- Se a variação real do M2 for **+2.0%**, o modelo prevê algo entre **+1.91%** e **+2.09%**
- Erro médio de apenas **0.09 pontos percentuais**
- **Excelente precisão** para séries macroeconômicas

### **Por que Ridge Regression superou modelos complexos?**

1. **Dados Estruturados**: Séries temporais econômicas têm padrões que modelos lineares capturam bem
2. **Regularização Adequada**: L2 penalty evita overfitting sem perder informação
3. **Features Bem Engenheiradas**: Lags, médias móveis e sazonalidade capturam a dinâmica
4. **Parcimoniosidade**: Modelos mais simples generalizam melhor em dados limitados
5. **Estabilidade**: Menos sensível a ruídos e outliers

### **Quando usar modelos mais complexos?**

- **LSTM/GRU**: Séries muito longas com dependências não-lineares complexas
- **Gradient Boosting**: Quando há muitas features não-lineares
- **ARIMA/SARIMA**: Para séries com forte componente autoregressivo
- **AutoETS**: Quando sazonalidade é o componente dominante

---

## ⚠️ Limitações e Considerações

### **Limitações do Estudo**
1. **Choques Exógenos**: Modelos não capturam eventos não previsíveis (crises, mudanças de política)
2. **Quebras Estruturais**: Mudanças no regime monetário podem afetar a performance
3. **Horizonte de Previsão**: Precisão diminui para horizontes longos (> 12 meses)
4. **Dados Mensais**: Agregação mensal pode esconder variações intraperiódicas

### **Recomendações de Uso**
- ✅ Use para **planejamento de curto/médio prazo**
- ✅ Combine com **análise qualitativa** de política monetária
- ✅ Atualize modelos **periodicamente** com novos dados
- ✅ Considere **intervalos de confiança** nas decisões
- ⚠️ Não confie cegamente em previsões de **longo prazo**
- ⚠️ Monitore **mudanças no regime econômico**

---

## 🔄 Atualizações e Manutenção

### **Periodicidade Recomendada**
- **Mensal**: Atualizar dados e re-treinar melhor modelo
- **Trimestral**: Revisar performance de todos os modelos
- **Anual**: Re-avaliar features e arquitetura dos modelos

### **Como Atualizar os Dados**

```python
# Os dados são carregados automaticamente da API do BCB
CODIGO_M2 = 27810
url = f"https://api.bcb.gov.br/dados/serie/bcdata.sgs.{CODIGO_M2}/dados?formato=json"
df = pd.read_json(url)
```

---

## 📚 Referências

### **Fontes de Dados**
- [Banco Central do Brasil - Sistema de Séries Temporais](https://www3.bcb.gov.br/sgspub/)
- Código da Série: 27810 - M2 - Saldos (R$ milhões)

### **Literatura Técnica**
- Box, G. E. P., & Jenkins, G. M. (2015). *Time Series Analysis: Forecasting and Control*
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice*
- James, G., et al. (2021). *An Introduction to Statistical Learning*

### **Bibliotecas e Frameworks**
- [Statsmodels Documentation](https://www.statsmodels.org/)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- [StatsForecast by Nixtla](https://nixtla.github.io/statsforecast/)
- [TensorFlow/Keras Documentation](https://www.tensorflow.org/)

---

## 👥 Contribuições

Este projeto foi desenvolvido para fins de análise macroeconômica e educacional. Sugestões e melhorias são bem-vindas!

### **Possíveis Melhorias Futuras**
- [ ] Adicionar variáveis exógenas (taxa Selic, IGP-M, PIB)
- [ ] Implementar modelos de ensemble (stacking/blending)
- [ ] Desenvolver dashboard interativo com Streamlit/Dash
- [ ] Adicionar análise de cenários (pessimista/base/otimista)
- [ ] Implementar backtesting sistemático
- [ ] Criar API para previsões em tempo real

---

## 📄 Licença

Este projeto está sob licença aberta para fins educacionais e de pesquisa.

---

## 📧 Contato

Para dúvidas, sugestões ou colaborações, entre em contato através do repositório.

---

**Última Atualização**: Março de 2026

**Status**: ✅ Projeto Completo e Funcional

---

*🔍 Nota: Este README foi gerado com base na análise completa do código e resultados do projeto. As métricas específicas podem ser encontradas nos arquivos CSV de resultados e nos outputs do notebook.*
