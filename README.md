# 📊 Desafio Data Science - Análise de Churn TelecomX

## 👨‍🎓 Informações do Aluno
**Nome:** André Lopes  
**Programa:** Especialização em Data Science  
**Instituição:** Alura Next One Education - ONE  
**Desafio:** Challenge 2 - Data Science  

## 🎯 Objetivo do Desafio
Realizar uma análise exploratória completa dos dados de churn da empresa TelecomX, aplicando técnicas de Data Science para identificar padrões de evasão de clientes e gerar insights estratégicos para redução do churn.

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

## 🚀 Como Executar

### Pré-requisitos
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Execução
1. Clone ou baixe o projeto
2. Navegue até o diretório do projeto
3. Inicie o Jupyter Notebook:
   ```bash
   jupyter notebook TelecomX_BR.ipynb
   ```
4. Execute as células sequencialmente

## 📊 Metodologia Aplicada (Data Science Pipeline)

### 🔄 **FASE 1: Extração e Carregamento (ETL)**
- Processamento de dados JSON semi-estruturados
- Normalização e estruturação em DataFrame
- Validação da integridade dos dados

### ⚙️ **FASE 2: Transformação e Feature Engineering**
- **Data Quality Assessment**: Identificação de inconsistências
- **Feature Engineering Estratégica**:
  - `Contas_Diarias`: Métrica de valor diário por cliente
  - `Valor_Por_Mes_Tenure`: Indicador de valor por tempo de relacionamento
  - `Cliente_Novo`: Segmentação temporal (≤12 meses)
  - `Total_Servicos_Adicionais`: Índice de engajamento com serviços

### 📈 **FASE 3: Análise Exploratória de Dados (EDA)**
- **Análise Univariada**: Distribuições e estatísticas descritivas
- **Análise Bivariada**: Relações entre variáveis e churn
- **Visualizações Estatísticas**: Gráficos profissionais para insights
- **Segmentação de Clientes**: Identificação de perfis de risco

### 🔗 **FASE 4: Análise de Correlações**
- Matriz de correlação entre variáveis numéricas
- Identificação de multicolinearidade
- Correlações com variável target (churn)

## 📈 Principais Descobertas do Desafio

### 🎯 **Métricas-Chave Identificadas**
- **Taxa de Churn Global**: 26.5% dos clientes
- **Segmento de Maior Risco**: Contratos mensais (42.7% de churn)
- **Perfil Crítico**: Clientes novos com contratos flexíveis

### 🔍 **Fatores de Risco Descobertos**
1. **📋 Tipo de Contrato**: Month-to-month apresenta maior evasão
2. **⏱️ Tempo de Relacionamento**: Clientes ≤12 meses são vulneráveis
3. **💳 Método de Pagamento**: Electronic check correlacionado com churn
4. **🌐 Serviços de Internet**: Paradoxo da fibra óptica
5. **👥 Demografia**: Idosos e clientes sem parceiros em risco

### 💡 **Insights Estratégicos Gerados**
- **Onboarding Crítico**: Primeiros 12 meses são decisivos
- **Valor Percebido**: Serviços adicionais reduzem churn
- **Experiência do Cliente**: Problemas específicos com fibra óptica
- **Segmentação Efetiva**: Diferentes perfis requerem abordagens distintas

## 🎯 Recomendações Baseadas em Dados

### 📊 **Estratégias de Retenção Propostas**

1. **🎯 Programa de Retenção para Novos Clientes**
   - Onboarding estruturado nos primeiros 6 meses
   - Acompanhamento proativo para clientes ≤12 meses
   - Incentivos específicos para conversão de contratos mensais

2. **💰 Otimização de Contratos e Pagamentos**
   - Descontos progressivos para contratos anuais/bianuais
   - Modernização dos métodos de pagamento eletrônico
   - Benefícios exclusivos por tempo de fidelidade

3. **🔧 Melhoria da Experiência com Serviços**
   - Investigação específica dos problemas com fibra óptica
   - Pacotes integrados com maior valor percebido
   - Suporte técnico especializado para segmentos de risco

4. **📈 Segmentação e Personalização**
   - Estratégias diferenciadas por perfil demográfico
   - Comunicação personalizada baseada em dados
   - Ofertas direcionadas por padrão de consumo

## 🎓 Conclusão do Desafio

Este projeto demonstrou a aplicação prática de técnicas de **Data Science** para resolver um problema real de negócio. Através da análise exploratória de dados, foi possível:

✅ **Identificar padrões** significativos nos dados de churn  
✅ **Quantificar fatores de risco** com precisão estatística  
✅ **Gerar insights acionáveis** para estratégias de retenção  
✅ **Aplicar metodologia científica** na análise de dados  
✅ **Criar visualizações profissionais** para comunicação de resultados  

### 📚 **Competências Demonstradas**
- **ETL e Data Wrangling** com Python/Pandas
- **Análise Exploratória de Dados (EDA)** completa
- **Feature Engineering** estratégica
- **Visualização de Dados** com Matplotlib/Seaborn
- **Storytelling com Dados** para insights de negócio
- **Metodologia Científica** aplicada a Data Science

---

**📊 Desafio concluído com sucesso | Especialização Data Science - Alura ONE**  
**👨‍🎓 André Lopes | 2024**