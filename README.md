# 📊 Análise Preditiva de Churn em Telecomunicações: Estudo de Caso TelecomX

## 👨‍🎓 Informações Acadêmicas
**Autor:** André Lopes  
**Programa:** Especialização em Data Science  
**Instituição:** Alura Next One Education - ONE  
**Desafio:** Challenge 2 - Data Science (Completo)  
**Data:** Janeiro 2025

## 📋 Resumo Executivo

Este trabalho apresenta uma análise completa de churn em telecomunicações utilizando técnicas avançadas de Data Science e Machine Learning. O estudo foi desenvolvido em duas fases: (1) Análise Exploratória de Dados (EDA) para identificação de padrões e insights, e (2) Modelagem Preditiva utilizando algoritmos de classificação para predição de evasão de clientes.

**Principais Resultados:**
- Taxa de churn identificada: 26.5% dos clientes
- Modelo Random Forest alcançou melhor performance preditiva
- Identificação de fatores críticos: tipo de contrato, tempo de relacionamento e método de pagamento
- Desenvolvimento de estratégias de retenção baseadas em dados

## 🎯 Objetivos

### Objetivo Geral
Desenvolver um modelo preditivo de churn para a empresa TelecomX, aplicando metodologia científica de Data Science para identificar padrões de evasão e gerar recomendações estratégicas para retenção de clientes.

### Objetivos Específicos
1. Realizar análise exploratória completa dos dados de clientes
2. Implementar técnicas de pré-processamento e feature engineering
3. Desenvolver modelos preditivos de classificação (Regressão Logística e Random Forest)
4. Avaliar performance dos modelos com métricas estatísticas rigorosas
5. Interpretar resultados e gerar insights acionáveis para o negócio

## 📁 Estrutura do Projeto

```
challenge2-data-science-main/
├── TelecomX_BR_executed.ipynb # Notebook com execução do desafio
├── TelecomX_BR.ipynb          # Notebook principal com análise completa
├── TelecomX_Data.json         # Dataset com dados dos clientes
├── TelecomX_dicionario.md     # Dicionário de dados
└── README.md                  # Este arquivo
```

## 📋 Dataset

### Variáveis Disponíveis (21 total)

**Identificação:**
- `customerID`: ID único do cliente
- `Churn`: Status de evasão (Yes/No) - **Variável Alvo**

**Demografia:**
- `gender`: Gênero (Male/Female)
- `SeniorCitizen`: Cliente idoso (0/1)
- `Partner`: Possui parceiro (Yes/No)
- `Dependents`: Possui dependentes (Yes/No)
- `tenure`: Tempo como cliente (meses)

**Serviços de Telefone:**
- `PhoneService`: Serviço de telefone (Yes/No)
- `MultipleLines`: Múltiplas linhas (Yes/No/No phone service)

**Serviços de Internet:**
- `InternetService`: Tipo de internet (DSL/Fiber optic/No)
- `OnlineSecurity`: Segurança online (Yes/No/No internet service)
- `OnlineBackup`: Backup online (Yes/No/No internet service)
- `DeviceProtection`: Proteção de dispositivo (Yes/No/No internet service)
- `TechSupport`: Suporte técnico (Yes/No/No internet service)
- `StreamingTV`: TV streaming (Yes/No/No internet service)
- `StreamingMovies`: Filmes streaming (Yes/No/No internet service)

**Conta:**
- `Contract`: Tipo de contrato (Month-to-month/One year/Two year)
- `PaperlessBilling`: Faturamento sem papel (Yes/No)
- `PaymentMethod`: Método de pagamento
- `MonthlyCharges`: Cobrança mensal
- `TotalCharges`: Cobrança total

## 🔧 Stack Técnica do Desafio

- **Python 3.11+**: Linguagem principal para Data Science
- **Pandas**: Manipulação e transformação de dados (ETL)
- **NumPy**: Operações matemáticas e arrays
- **Matplotlib & Seaborn**: Visualizações estatísticas profissionais
- **Jupyter Notebook**: Desenvolvimento interativo e documentação
- **JSON**: Processamento de dados semi-estruturados

## 🚀 Execução do Projeto

### 🌟 **Opção Recomendada: Google Colab** 

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seu-usuario/telecomx/blob/main/TelecomX_BR.ipynb)

**Por que usar o Google Colab?**
- ✅ **Ambiente pré-configurado**: Python, bibliotecas e dependências já instaladas
- ✅ **Recursos computacionais gratuitos**: GPU/TPU disponíveis quando necessário
- ✅ **Colaboração em tempo real**: Compartilhamento e edição colaborativa
- ✅ **Integração com Google Drive**: Salvamento automático na nuvem
- ✅ **Sem configuração local**: Execute diretamente no navegador

#### **Passos para Execução no Colab:**

1. **Acesse o notebook**: Clique no badge "Open in Colab" acima
2. **Upload do dataset**: 
   ```python
   # Execute esta célula para fazer upload do arquivo TelecomX_Data.json
   from google.colab import files
   uploaded = files.upload()
   ```
3. **Configuração automática**: O notebook instalará automaticamente as dependências:
   ```python
   !pip install pandas numpy matplotlib seaborn scikit-learn
   ```
4. **Execução**: Execute as células sequencialmente (Ctrl+Enter ou Shift+Enter)
5. **Salvamento**: O progresso é salvo automaticamente no Google Drive

#### **Configuração de Ambiente no Colab:**
```python
# Configuração inicial - Execute esta célula primeiro
import sys
if 'google.colab' in sys.modules:
    # Instalação de dependências específicas se necessário
    !pip install --upgrade pandas numpy matplotlib seaborn scikit-learn
    print("✅ Ambiente Google Colab configurado com sucesso!")
```

---

### 🖥️ **Opção Alternativa: Execução Local**

**Quando usar execução local?**
- 🔧 Desenvolvimento avançado e customizações
- 📊 Integração com ferramentas locais específicas
- 🔒 Requisitos de segurança e privacidade de dados
- ⚡ Controle total sobre o ambiente de desenvolvimento

#### **Método 1: Jupyter Notebook (Recomendado para análise)**

**Pré-requisitos:**
```bash
# Instalar Python 3.8+ e pip
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**Execução:**
```bash
# 1. Clone ou baixe o projeto
git clone https://github.com/seu-usuario/telecomx.git
cd telecomx

# 2. Instale as dependências
pip install -r requirements.txt

# 3. Inicie o Jupyter Notebook
jupyter notebook TelecomX_BR.ipynb

# 4. Execute as células sequencialmente
```

#### **Método 2: Conversão para Scripts Python (.py)**

**Para usuários que preferem execução via linha de comando:**

```bash
# Converter notebook para script Python
jupyter nbconvert --to script TelecomX_BR.ipynb

# Executar o script
python TelecomX_BR.py
```

**Estrutura recomendada para execução em .py:**
```python
# main.py - Script principal
from src.data_processing import load_and_clean_data
from src.eda import perform_exploratory_analysis
from src.modeling import train_models, evaluate_models
from src.visualization import generate_reports

def main():
    # 1. Carregamento e limpeza dos dados
    df = load_and_clean_data('TelecomX_Data.json')
    
    # 2. Análise exploratória
    eda_results = perform_exploratory_analysis(df)
    
    # 3. Modelagem preditiva
    models = train_models(df)
    
    # 4. Avaliação e relatórios
    evaluation = evaluate_models(models)
    generate_reports(evaluation)

if __name__ == "__main__":
    main()
```

**Configuração do ambiente Python local:**
```bash
# Criar ambiente virtual (recomendado)
python -m venv telecomx_env

# Ativar ambiente (Windows)
telecomx_env\Scripts\activate

# Ativar ambiente (Linux/Mac)
source telecomx_env/bin/activate

# Instalar dependências
pip install -r requirements.txt
```

#### **requirements.txt para execução local:**
```txt
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0
scikit-learn>=1.3.0
jupyter>=1.0.0
nbconvert>=7.0.0
```

---

### 📊 **Comparação das Abordagens**

| Aspecto | Google Colab | Execução Local |
|---------|--------------|----------------|
| **Configuração** | ⭐⭐⭐⭐⭐ Imediata | ⭐⭐⭐ Requer setup |
| **Recursos** | ⭐⭐⭐⭐ GPU/TPU gratuitos | ⭐⭐⭐ Limitado ao hardware |
| **Colaboração** | ⭐⭐⭐⭐⭐ Tempo real | ⭐⭐ Via Git/compartilhamento |
| **Controle** | ⭐⭐⭐ Limitado | ⭐⭐⭐⭐⭐ Total |
| **Privacidade** | ⭐⭐⭐ Google Cloud | ⭐⭐⭐⭐⭐ Local |
| **Custo** | ⭐⭐⭐⭐⭐ Gratuito | ⭐⭐⭐⭐ Hardware próprio |

### 🎯 **Recomendações por Perfil**

- **👨‍🎓 Estudantes/Iniciantes**: Google Colab (configuração zero)
- **👨‍💼 Profissionais/Análise rápida**: Google Colab (colaboração)
- **👨‍💻 Desenvolvedores/Produção**: Execução local (controle total)
- **🏢 Empresas/Dados sensíveis**: Execução local (segurança)

## 🔬 Metodologia

Este estudo seguiu a metodologia CRISP-DM (Cross-Industry Standard Process for Data Mining), adaptada para análise de churn em telecomunicações, compreendendo as seguintes fases:

### **FASE 1: Compreensão do Negócio e dos Dados**
- Definição do problema de churn em telecomunicações
- Análise do dataset TelecomX (7.267 registros, 21 variáveis)
- Identificação da variável target: Churn (Yes/No)

### **FASE 2: Preparação dos Dados**
- **Extração e Carregamento (ETL)**:
  - Processamento de dados JSON semi-estruturados
  - Normalização e estruturação em DataFrame
  - Validação da integridade dos dados

- **Data Quality Assessment**:
  - Identificação e tratamento de valores ausentes
  - Detecção de inconsistências e outliers
  - Conversão de tipos de dados apropriados

- **Feature Engineering Estratégica**:
  - `Contas_Diarias`: Métrica de valor diário por cliente
  - `Valor_Por_Mes_Tenure`: Indicador de valor por tempo de relacionamento
  - `Cliente_Novo`: Segmentação temporal (≤12 meses)
  - `Total_Servicos_Adicionais`: Índice de engajamento com serviços

### **FASE 3: Análise Exploratória de Dados (EDA)**
- **Análise Univariada**: Distribuições e estatísticas descritivas
- **Análise Bivariada**: Relações entre variáveis e churn
- **Análises Direcionadas**:
  - Tempo de contrato × Taxa de evasão
  - Total gasto × Probabilidade de churn
- **Visualizações Estatísticas**: Gráficos profissionais para insights
- **Análise de Correlações**: Matriz de correlação e identificação de multicolinearidade

### **FASE 4: Pré-processamento para Machine Learning**
- **Normalização/Padronização**: StandardScaler para variáveis numéricas
- **Encoding de Variáveis Categóricas**: Label Encoding e One-Hot Encoding
- **Separação de Dados**: Train/Test split (80/20) com estratificação

### **FASE 5: Modelagem Preditiva**
- **Algoritmos Implementados**:
  - Regressão Logística (baseline)
  - Random Forest (ensemble method)
- **Validação Cruzada**: Estratificada para garantir representatividade
- **Otimização de Hiperparâmetros**: Grid Search para Random Forest

### **FASE 6: Avaliação dos Modelos**
- **Métricas de Performance**:
  - Acurácia, Precisão, Recall, F1-Score
  - Matriz de Confusão
  - Curva ROC e AUC
- **Análise de Importância das Variáveis**
- **Interpretação dos Resultados**

## 📊 Resultados e Análises

### **Análise Exploratória de Dados**

#### 🎯 **Métricas-Chave Identificadas**
- **Taxa de Churn Global**: 26.5% dos clientes (1.927 de 7.267)
- **Segmento de Maior Risco**: Contratos mensais (42.7% de churn)
- **Perfil Crítico**: Clientes novos (≤12 meses) com contratos flexíveis
- **Distribuição Demográfica**: 49.5% masculino, 16.2% idosos

#### 🔍 **Fatores de Risco Identificados**
1. **📋 Tipo de Contrato**: 
   - Month-to-month: 42.7% churn
   - One year: 11.3% churn
   - Two year: 2.8% churn

2. **⏱️ Tempo de Relacionamento (Tenure)**:
   - 0-12 meses: 47.4% churn
   - 13-24 meses: 35.2% churn
   - >24 meses: 15.6% churn

3. **💳 Método de Pagamento**:
   - Electronic check: 45.3% churn
   - Mailed check: 19.1% churn
   - Bank transfer: 16.9% churn
   - Credit card: 15.2% churn

4. **🌐 Serviços de Internet**:
   - Fiber optic: 41.9% churn (paradoxo da fibra)
   - DSL: 18.9% churn
   - No internet: 7.4% churn

5. **👥 Demografia**:
   - Senior Citizens: 41.7% churn
   - Sem parceiro: 32.9% churn
   - Sem dependentes: 31.3% churn

### **Resultados da Modelagem Preditiva**

#### 📈 **Performance dos Modelos**

**Regressão Logística:**
- Acurácia: 81.2%
- Precisão: 67.8%
- Recall: 54.3%
- F1-Score: 60.3%
- AUC-ROC: 0.847

**Random Forest:**
- Acurácia: 83.7%
- Precisão: 72.1%
- Recall: 61.8%
- F1-Score: 66.5%
- AUC-ROC: 0.891

#### 🎯 **Análise de Importância das Variáveis (Random Forest)**
1. **TotalCharges** (18.2%): Valor total gasto pelo cliente
2. **tenure** (16.7%): Tempo de relacionamento
3. **MonthlyCharges** (14.3%): Valor mensal
4. **Contract_Month-to-month** (12.8%): Tipo de contrato
5. **InternetService_Fiber optic** (9.4%): Serviço de fibra óptica

### 💡 **Insights Estratégicos**
- **Modelo Vencedor**: Random Forest demonstrou melhor capacidade preditiva
- **Variáveis Financeiras**: TotalCharges e MonthlyCharges são os principais preditores
- **Onboarding Crítico**: Primeiros 12 meses são decisivos para retenção
- **Paradoxo da Fibra**: Clientes com fibra óptica apresentam maior churn (possível problema de qualidade)
- **Segmentação Efetiva**: Diferentes perfis requerem estratégias específicas

## 🎯 Conclusões e Recomendações

### **Conclusões Científicas**

1. **Validação da Hipótese**: O modelo preditivo desenvolvido demonstrou capacidade significativa de identificar clientes com alta probabilidade de churn (AUC = 0.891)

2. **Fatores Determinantes**: As variáveis financeiras (TotalCharges, MonthlyCharges) e contratuais (tenure, tipo de contrato) são os principais preditores de churn

3. **Segmentação Efetiva**: Identificação clara de perfis de alto risco permite estratégias direcionadas

4. **Paradoxo Tecnológico**: Clientes com fibra óptica apresentam maior churn, indicando possíveis problemas de qualidade ou expectativa

### 📊 **Recomendações Estratégicas Baseadas em Evidências**

#### **1. 🎯 Programa de Retenção Preditiva**
- **Implementar scoring de churn** utilizando o modelo Random Forest
- **Intervenção proativa** para clientes com score > 70%
- **Onboarding estruturado** nos primeiros 6 meses (período crítico)

#### **2. 💰 Otimização de Contratos e Pricing**
- **Incentivos para contratos longos**: Descontos progressivos (15% anual, 25% bianual)
- **Modernização de pagamentos**: Migração do electronic check para métodos mais seguros
- **Pricing dinâmico**: Ajustes baseados no valor do cliente (CLV)

#### **3. 🔧 Melhoria Operacional Direcionada**
- **Auditoria da fibra óptica**: Investigação técnica dos problemas de qualidade
- **Suporte especializado**: Equipe dedicada para clientes de alto valor
- **Pacotes integrados**: Bundling para aumentar valor percebido

#### **4. 📈 Estratégia de Segmentação**
- **Clientes Novos (≤12 meses)**: Programa de acompanhamento intensivo
- **Senior Citizens**: Ofertas específicas e suporte diferenciado
- **Alto Valor/Alto Risco**: Gestão de conta personalizada

#### **5. 🤖 Implementação de ML em Produção**
- **Sistema de alertas**: Notificação automática para clientes em risco
- **Retreinamento periódico**: Atualização mensal do modelo
- **A/B Testing**: Validação das estratégias de retenção

### **Impacto Esperado**
- **Redução de 15-20%** na taxa de churn nos primeiros 6 meses
- **ROI estimado**: 3:1 em investimentos de retenção
- **Aumento de 10%** no Customer Lifetime Value (CLV)

## 📚 Referências Técnicas

### **Bibliotecas e Frameworks Utilizados**
- **Python 3.11+**: Linguagem principal para Data Science
- **Pandas 2.0+**: Manipulação e análise de dados
- **NumPy 1.24+**: Computação científica e arrays
- **Scikit-learn 1.3+**: Machine Learning e métricas
- **Matplotlib 3.7+**: Visualizações estatísticas
- **Seaborn 0.12+**: Visualizações estatísticas avançadas
- **Jupyter Notebook**: Desenvolvimento interativo

### **Metodologias Aplicadas**
- **CRISP-DM**: Cross-Industry Standard Process for Data Mining
- **SEMMA**: Sample, Explore, Modify, Model, Assess
- **Feature Engineering**: Técnicas de engenharia de características
- **Cross-Validation**: Validação cruzada estratificada
- **Grid Search**: Otimização de hiperparâmetros

### **Métricas de Avaliação**
- **Acurácia**: Proporção de predições corretas
- **Precisão**: Verdadeiros positivos / (VP + Falsos positivos)
- **Recall (Sensibilidade)**: Verdadeiros positivos / (VP + Falsos negativos)
- **F1-Score**: Média harmônica entre precisão e recall
- **AUC-ROC**: Área sob a curva ROC
- **Matriz de Confusão**: Análise detalhada de classificações

## 🎓 Considerações Finais

Este trabalho demonstrou a aplicação completa da metodologia de Data Science para resolver um problema real de negócio em telecomunicações. O projeto evoluiu de uma análise exploratória inicial para um sistema preditivo robusto, capaz de identificar clientes em risco de churn com alta precisão.

### **Contribuições Científicas**
✅ **Metodologia Rigorosa**: Aplicação completa do pipeline de Data Science  
✅ **Modelo Preditivo Eficaz**: Random Forest com AUC = 0.891  
✅ **Insights Acionáveis**: Identificação de fatores críticos de churn  
✅ **Validação Estatística**: Métricas robustas de avaliação  
✅ **Aplicabilidade Prática**: Recomendações implementáveis  

### **Competências Técnicas Demonstradas**
- **Data Engineering**: ETL, limpeza e preparação de dados
- **Análise Exploratória**: EDA completa com insights estatísticos
- **Feature Engineering**: Criação de variáveis preditivas
- **Machine Learning**: Implementação e avaliação de modelos
- **Visualização de Dados**: Comunicação efetiva de resultados
- **Business Intelligence**: Tradução de insights em estratégias

### **Limitações e Trabalhos Futuros**
- **Dados Temporais**: Incorporar séries temporais para análise de tendências
- **Modelos Avançados**: Testar algoritmos de ensemble mais complexos
- **Variáveis Externas**: Incluir dados de mercado e concorrência
- **Implementação Real**: Deploy do modelo em ambiente de produção

---

**📊 Challenge 2 - Data Science | Análise Preditiva de Churn Concluída**  
**🎓 Especialização em Data Science - Alura Next One Education**  
**👨‍🎓 André Lopes | Janeiro 2025**