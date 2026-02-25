<h1 align="center">📊 TelecomX - Análise Estratégica de Evasão de Clientes (Churn)</h1>

---

## 📌 Contexto do Projeto

Este projeto foi desenvolvido com o objetivo de analisar o alto índice de evasão de clientes (Churn) da TelecomX.

A empresa apresenta uma taxa de churn de **26,54%**, indicando que aproximadamente **1 em cada 4 clientes cancela o serviço**, gerando impacto direto na receita recorrente e na previsibilidade financeira.

O projeto teve foco na **coleta, tratamento, análise exploratória e geração de insights estratégicos**, utilizando Python e suas principais bibliotecas para apoiar a tomada de decisão.

---

## 🎯 Objetivos do Projeto

- Coletar e tratar a base de dados da TelecomX  
- Realizar análise exploratória dos dados (EDA)  
- Identificar padrões associados à evasão  
- Gerar insights estratégicos para retenção  
- Apoiar decisões orientadas por dados  

---

## 🗂️ Base de Dados

- **Formato:** JSON  
- **Origem:** Repositório público no GitHub  
- **Total de registros:** 7.267 clientes  
- Estrutura original com JSON aninhado, exigindo normalização para estrutura tabular.

---

## 🧱 Estrutura do Dataset (Após Normalização)

A base passou por processo de normalização, resultando em estrutura tabular com variáveis relacionadas a:

- Perfil demográfico  
- Serviços contratados  
- Tipo de contrato  
- Método de pagamento  
- Tempo de permanência (tenure)  
- Valores mensais e totais pagos  
- Variável alvo: **Churn**

---

## 🔍 Principais Etapas do Projeto

### 1️⃣ Importação dos Dados
- Carregamento via URL pública em formato JSON

### 2️⃣ Limpeza e Tratamento
- Normalização de colunas aninhadas  
- Ajuste de tipos de dados  
- Tratamento de valores ausentes  
- Criação de variáveis derivadas  

### 3️⃣ Análise Exploratória (EDA)
- Distribuição de churn (26,54%)  
- Análise de variáveis categóricas  
- Comparações entre clientes ativos e cancelados  

### 4️⃣ Avaliação de Impacto
- Relação entre churn e:
  - Tipo de contrato
  - Método de pagamento
  - Tempo de permanência
  - Valor mensal
  - Serviços contratados

### 5️⃣ Visualização de Dados
- Gráficos de barras  
- Barras empilhadas  
- Gráficos de distribuição  
- Heatmap de correlação  

---

## 📊 Principais Insights Estratégicos

### 🔹 Tipo de Contrato (Principal Fator)
- **Month-to-month:** 42,71% de churn  
- **One year:** 11,27%  
- **Two year:** 2,83%  

Clientes com contrato mensal apresentam risco significativamente maior.

---

### 🔹 Tempo de Permanência
- Clientes que cancelaram: **10 meses (média)**  
- Clientes ativos: **38 meses (média)**  

O churn ocorre principalmente nos primeiros meses de contrato.

---

### 🔹 Método de Pagamento
- **Electronic check:** 45,29% (maior churn)  
- Pagamentos automáticos apresentam menor evasão  

---

### 🔹 Valor Mensal
- Clientes que cancelaram pagam, em média, **79,65**  
- Clientes ativos pagam, em média, **64,43**

Indício de sensibilidade ao preço.

---

### 🔹 Perfil de Maior Risco

Cliente com:
- Contrato mensal  
- 1 a 5 meses de permanência  
- Pagamento via Electronic Check  
- Sem serviços adicionais  
- Internet fibra óptica  
- Sem parceiro e sem dependentes  

---

## 🧠 Conclusão Executiva

A evasão está concentrada principalmente em clientes:

- Com contrato mensal  
- Nos primeiros 12 meses  
- Sem pagamento automático  
- Com mensalidade mais elevada  

O modelo contratual e o estágio inicial do ciclo de vida do cliente são os principais direcionadores de churn.

---

## 🚀 Recomendações Estratégicas

- Incentivar migração para contratos anuais e bienais  
- Criar programa de retenção focado nos primeiros 12 meses  
- Oferecer benefícios para adesão a pagamento automático  
- Desenvolver pacotes mais completos para clientes com poucos serviços  
- Implementar modelo preditivo de churn  
- Monitoramento contínuo de clientes em risco  

---

## 🛠️ Tecnologias Utilizadas

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-ffffff?style=for-the-badge&logo=python)
![Seaborn](https://img.shields.io/badge/Seaborn-2E8B57?style=for-the-badge&logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-FA0F00?style=for-the-badge&logo=jupyter)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github)

---

## 📈 Próximos Passos

- Construção de modelo de Machine Learning para previsão de churn  
- Criação de dashboard executivo para acompanhamento gerencial  
- Automação de monitoramento de cancelamentos  
- Estruturação de pipeline analítico contínuo  

---

## 👨‍💻 Desenvolvedor

| [<img loading="lazy" src="https://github.com/user-attachments/assets/67049ae6-daaf-4374-955c-c96e04310e6e?v=4" width=115><br><sub>Nicolas David</sub>](https://github.com/nicolasdavid-datascience) |
| :---: |

---

## 📜 Licença

Este projeto é open-source e está disponível para uso livre.