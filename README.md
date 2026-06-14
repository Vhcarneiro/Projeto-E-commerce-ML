# 🛒 Análise de Clientes Olist — Pipeline de Dados e Segmentação com ML

> Projeto de engenharia de dados e machine learning não supervisionado desenvolvido por um time de 10 desenvolvedoras, utilizando o dataset público de e-commerce brasileiro da Olist.

---

## 📌 Visão geral

Este projeto implementa um pipeline completo de dados — da ingestão ao produto final — com o objetivo de responder às seguintes perguntas de negócio:

- Quem são os clientes VIP?
- Quais desses clientes estão em risco de churn?
- Qual o ticket médio dos clientes responsáveis por 80% do faturamento?
- Qual o tempo médio entre compras?
- Qual a taxa de recompra por faixa de tempo (30/60/90 dias)?
- Temos clientes recorrentes? Qual o percentual?

---

## 🏗️ Arquitetura — Medallion Architecture

O projeto segue a arquitetura medallion (bronze → silver → gold), implementada no **Supabase/PostgreSQL**.

```
Dataset Olist (CSV)
        ↓
┌─────────────────────────────────────────────────────────┐
│  BRONZE — dados brutos carregados sem transformação      │
│  Tabelas: orders, customers, products, payments, etc.    │
└─────────────────────────────────────────────────────────┘
        ↓
┌─────────────────────────────────────────────────────────┐
│  SILVER — dados tratados, limpos e enriquecidos          │
│  Views analíticas: RFM, recompra, recorrência,           │
│  outliers, sazonalidade, logística                       │
└─────────────────────────────────────────────────────────┘
        ↓
┌──────────────────────────┐   ┌──────────────────────────┐
│  GOLD — produção         │   │  GOLD_ML — experimentos  │
│  Consumido pelo          │   │  Pipeline de ML:          │
│  dashboard Streamlit     │   │  feature engineering,     │
│  Estável, somente leitura│   │  clustering, modelos      │
└──────────────────────────┘   └──────────────────────────┘
```

### Por que dois schemas gold?

A separação entre `gold` e `gold_ml` segue o princípio de **ambiente de produção vs. ambiente de experimentação**, equivalente ao conceito de `PROD` e `HML/DEV` no desenvolvimento de software:

| | `gold/` | `gold_ml/` |
|---|---|---|
| Equivale a | Produção (PROD) | Homologação + Dev (HML/DEV) |
| Quem acessa | Streamlit + todas as devs (leitura e desenvolvimento) | Databricks + Jupyter Notebook 
| Pode modificar? | ❌ Somente leitura via views | ✅ Livre para experimentar |
| Propósito | Dashboard final estável | Experimentos de ML sem risco |

As devs que estão trabalhando no dashboard consomem os dados através de **views somente leitura** criadas no schema `gold/` que apontam para o `gold_ml/` — sem nunca ter acesso direto às tabelas originais. Isso garante que experimentos, retreinos e ajustes de features não quebrem o dashboard em produção.

Quando um modelo é aprovado pelo grupo, o resultado é **promovido** para o `gold/` via view, alimentando o Streamlit automaticamente sem duplicação de dados.

---

## 🗂️ Estrutura do repositório

```
olist-data-project/
├── notebooks/
│   ├── 01_agregacoes_analiticas.ipynb
│   ├── 02_encoding.ipynb
│   ├── 03_multicolinearidade.ipynb
│   ├── 04_reducao_dimensionalidade.ipynb
│   ├── 05_robust_scaler.ipynb
│   └── 06_kmeans_clustering.ipynb
├── modelos/
│   ├── robust_scaler.pkl
│   └── kmeans_final.pkl
├── dashboard/
│   ├── app.py
│   ├── conexao.py
│   ├── requirements.txt
│   └── pages/
│       ├── 1_visao_geral.py
│       ├── 2_clientes_recompra.py
│       ├── 3_logistica.py
│       ├── 4_sazonalidade.py
│       └── 5_segmentacao_ml.py
├── sql/
│   ├── bronze/
│   ├── silver/
│   ├── gold/
│   └── gold_ml/
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🛠️ Stack tecnológica

| Camada | Tecnologia | Função |
|---|---|---|
| Banco de dados | Supabase / PostgreSQL | Armazenamento de todas as camadas |
| Segurança | RLS (Row Level Security) | Controle de acesso por linha |
| Processamento ML | Databricks Community Edition | Feature engineering e clustering |
| Validação local | Jupyter Notebook + psycopg2 | Validação cruzada dos modelos |
| Dashboard | Streamlit | Visualização do produto final |
| Versionamento | GitHub | Controle de código e notebooks |
| Deploy | Streamlit Community Cloud | Publicação do dashboard |

---

## 🔒 Segurança e governança

- **RLS habilitado** em todas as tabelas dos schemas `bronze`, `silver`, `gold` e `gold_ml`
- **Views com `security_invoker = true`** para respeitar as políticas de acesso do usuário que consulta
- **Roles individuais** para as 4 devs experientes com escrita no `gold_ml`
- **Role `authenticated`** com acesso de leitura nos schemas `silver` e `gold` (via views)
- **Credenciais via `.env`** — nunca versionadas no Git
- **Streamlit Secrets** para variáveis de ambiente no ambiente de produção

```
# Nunca sobe para o GitHub:
.env
*.pkl (opcional — dependendo da política do grupo)
```

---

## 🤖 Pipeline de Machine Learning

O objetivo do ML é segmentar clientes com base no framework **RFM** (Recência, Frequência, Monetário), identificando:

- Clientes VIP ativos
- Clientes VIP em risco de churn
- Clientes com baixo engajamento
- Novos clientes com potencial

### Etapas do pipeline

```
1. Construção de agregações analíticas   → gold_ml.tabela_unica_ml
2. Encoding de variáveis qualitativas    → sklearn LabelEncoder / get_dummies
3. Análise de multicolinearidade         → matriz de correlação (threshold 0.85)
4. Redução de dimensionalidade           → PCA (95% de variância explicada)
5. Escalonamento                         → RobustScaler (resistente a outliers)
6. Clustering                            → K-Means (K ideal via cotovelo + silhouette)
7. Resultado salvo                       → gold_ml.clientes_segmentados_vFinal
8. Promoção para produção                → gold.vw_clientes_segmentados (view)
```

### Onde o ML roda

- **Databricks Community Edition** — 2 duplas de devs experientes testam configurações diferentes (variações de K e features)
- **Jupyter local** — 6 devs fazem o mesmo pipeline para validação cruzada

Os resultados são comparados antes de qualquer promoção para o `gold/`.

---

## 📊 Dashboard Streamlit

O dashboard é dividido em 5 abas, cada uma desenvolvida por uma dupla:

| Aba | Conteúdo | Fonte de dados |
|---|---|---|
| Visão Geral | KPIs principais, faturamento, volume | `silver.tabela_analitica_vendas` |
| Clientes e Recompra | Pareto, taxa de recompra, recorrência | `silver.vw_*` |
| Segmentação | Produtos mais comprados, categorias, UF cliente | `silver.view_impacto_atraso` |
| Sazonalidade | Vendas por mês e horário de pico | `silver.view_sazonalidade_vendas` |
| Segmentação ML | Clusters, perfil VIP, risco de churn | `gold.vw_clientes_segmentados` |

**Link do dashboard:** _a definir após o deploy_

---

## 🚀 Como rodar localmente

### Pré-requisitos

```bash
pip install -r requirements.txt
```

### Configurar o `.env`

```
DB_HOST=db.xxxx.supabase.co
DB_NAME=postgres
DB_USER=postgres
DB_PASSWORD=sua_senha
DB_PORT=6543
```

### Rodar o dashboard

```bash
streamlit run dashboard/app.py
```

### Rodar os notebooks de ML

Abra os notebooks da pasta `/notebooks/` no Jupyter local ou importe no Databricks Community Edition.

---

## 👥 Time

Projeto desenvolvido por 10 desenvolvedoras como parte de projeto prático de formação em engenharia e ciência de dados, visando criação de portfólio. Temosmum grupo de mais de 10 mulheres que sendo as desenvolvedoras a sua maioria. Eu atuo nesse projeto como Tech PO e também como desenvolvedora/cientista de dados.


---

## 📁 Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — disponível no Kaggle sob licença CC BY-NC-SA 4.0.

---

## 📄 Licença

Este projeto é de uso educacional e não possui fins comerciais.
