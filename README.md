# Framework: EDA & Outlier Treatment

This script serves as a baseline for starting data analysis, standardizing data cleaning, type correction, and statistical treatment of outliers.

## 📋 Script Workflow:

### 1. Pre-processing & Typing
- Identifies columns that look numerical but are actually identifiers (ID, Zip Code, Phone Number).
- Converts them to **String (Text)** to prevent incorrect mathematical calculations.
- Standardizes null values (`NaN`) generated during conversion.

### 2. Missing Data Map
- Generates a visual heatmap (using `missingno` lib) to quickly identify the "health" of the columns and spot missing data.

### 3. Inconsistency Correction (Case: Age)
- Detects logically impossible values (e.g., Age > 1000).
- **Action:** Replaces incorrect values with the **Median** age (Median is used because it is less sensitive to extremes than the Mean).

### 4. Outlier Treatment (Case: Income)
Uses the **Interquartile Range (IQR / Boxplot)** statistical method:
- Calculates Quartiles (Q1 and Q3) and the IQR.
- Defines mathematical thresholds for "Normal", "Moderate Outlier", and "Extreme Outlier".
- Creates a flag column (`outlier_renda`) and filters the dataset to keep only consistent data.

### 5. Automated Report
- Generates an interactive dashboard (using `sweetviz` lib) comparing variables and data distribution.

---

# Framework: AED e Tratamento de Outliers

Este script serve como base para iniciar análises de dados, padronizando a limpeza, correção de tipos e tratamento estatístico de valores discrepantes (outliers).

## 📋 O que este script executa:

### 1. Pré-processamento e Tipagem
- Identifica colunas que parecem números mas são identificadores (CPF, CEP, Telefone).
- Converte para **Texto (String)** para evitar cálculos matemáticos errados.
- Padroniza valores nulos (`NaN`) gerados na conversão.

### 2. Mapa de Dados Faltantes
- Gera uma visualização gráfica (lib `missingno`) para identificar rapidamente a "saúde" das colunas e onde faltam dados.

### 3. Correção de Inconsistências (Case: Idade)
- Detecta valores logicamente impossíveis (ex: idade > 1000 anos).
- **Ação:** Substitui o valor errado pela **Mediana** da idade (usamos a mediana pois ela é menos afetada por extremos do que a média).

### 4. Tratamento de Outliers (Case: Renda)
Utiliza o método estatístico do **Intervalo Interquartil (IQR / Boxplot)**:
- Calcula os Quartis (Q1 e Q3) e o IQR.
- Define limites matemáticos para o que é "Normal", "Outlier Moderado" e "Extremo".
- Cria uma flag (`outlier_renda`) e filtra o dataset para manter apenas dados consistentes.

### 5. Relatório Automatizado
- Gera um dashboard interativo (lib `sweetviz`) comparando as variáveis e a distribuição dos dados.