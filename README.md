# Predição de Faixas Salariais na Área de Dados no Brasil

> **Estudo de ETL (Extract, Transform, Load), Análise Exploratória e Modelagem Preditiva**  
> **Instituição:** Universidade do Distrito Federal (UnDF) — Bacharelado em Ciência da Computação  
> **Autores:** Maria Paula Ferreira e Pedro Cartaxo  

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

---

## 🎯 1. O Problema e a Pergunta de Negócio

O projeto resolve um problema de **classificação multiclasse ordenada** a partir de dados reais do mercado brasileiro de tecnologia e dados:

- **Pergunta central:** *Em qual das 13 faixas salariais mensais ordenadas se enquadra um profissional da área de dados no Brasil?*
- **Momento da previsão:** No ato do preenchimento da pesquisa (ou em cenários de mapeamento de mercado/RH), conhecendo-se o perfil demográfico, formação, cargo, senioridade, localização, setor de atuação e stack tecnológica do profissional, sem acesso direto à sua remuneração.
- **Unidade de análise (1 linha):** Cada registro representa a resposta individual de um profissional participante da pesquisa (`5.217` respondentes brutos $\rightarrow$ `4.861` registros válidos com faixa salarial declarada).
- **Variável-alvo (`target`):** Faixa salarial mensal bruta reportada (**13 classes ordenadas**, de *"Menos de R$ 1.000/mês"* até *"Acima de R$ 40.000/mês"*).

---

## 🗄️ 2. Fonte de Dados (Extract)

Os dados provêm da pesquisa **State of Data Brazil 2024–2025**, conduzida pela comunidade **Data Hackers** e disponibilizada publicamente no Kaggle:

- **Dataset:** [State of Data Brazil 2024–2025 (Kaggle)](https://www.kaggle.com/datasets/datahackers/state-of-data-brazil-20242025)
- **Volume:** `5.217` respostas brutas (`4.861` ativas com salário informado) estruturadas em 8 blocos temáticos do questionário:
  1. *Parte 1 – Dados demográficos*
  2. *Parte 2 – Dados sobre carreira (contém a variável-alvo)*
  3. *Parte 3 – Desafios dos gestores de times de dados (condicional a cargos de gestão)*
  4. *Parte 4 – Conhecimentos na área de dados (linguagens, ferramentas, nuvem e IA)*
  5. *Parte 5 – Objetivos na área de dados*
  6. *Parte 6 – Conhecimentos em Engenharia de Dados (DE) (condicional à trilha)*
  7. *Parte 7 – Conhecimentos em Análise de Dados (DA) (condicional à trilha)*
  8. *Parte 8 – Conhecimentos em Ciência de Dados (DS) (condicional à trilha)*

---

## ⚙️ 3. Arquitetura do Pipeline (ETL & Machine Learning)

O fluxo foi desenhado para garantir **rastreabilidade, reprodutibilidade e ausência total de vazamento de dados (*data leakage*)**:

```text
[Extract: CSV Kaggle (5.217 linhas)]
       │
       ▼
[Sanitização Inicial & Schema] ──► Correção de tipos, filtro de alvo válido (4.861) e remoção de vazamento
       │
       ▼
[Split Estratificado 80/20] ────► Separação única (3.888 Treino vs. 973 Teste) antes da exploração
       │
       ├──► [EDA no Treino] ─────► Taxonomia das variáveis, análise de NaN condicionais e gráficos
       │
       ▼
[Transform: Pipeline Sklearn] ──► Ajustado (.fit) APENAS no treino (Imputação, Encoders e Escala)
       │
       ▼
[Load & Modelagem (CV)] ───────► Baseline (Dummy) vs. Modelos + Ajuste de Hiperparâmetros
       │
       ▼
[Avaliação Final no Teste] ─────► Execução única (973 amostras), MAE ordinal e matriz de confusão
```

### Etapas Detalhadas do Estudo

1. **Extração e Saneamento de Tipos:** Leitura do arquivo bruto, normalização dos cabeçalhos multi-nível, correção de tipagens interpretadas incorretamente na importação (ex.: faixas ordinais e variáveis numéricas lidas como texto), descarte dos `356` registros sem variável-alvo preenchida e verificação de duplicatas.
2. **Prevenção de Vazamento (*Data Leakage*):** Remoção de colunas que carregam informação direta ou indireta sobre a remuneração e divisão estratificada (`train_test_split(..., stratify=y, random_state=42)`) garantindo zero sobreposição entre treino (`3.888`) e teste (`973`).
3. **Análise Exploratória (EDA):** Mapeamento da taxonomia estatística (numérica contínua/discreta; categórica nominal, ordinal e binária), diagnóstico de valores ausentes estruturais (pulos condicionais entre as 8 partes do formulário) e visualizações descritivas com conclusões documentadas exclusivamente no conjunto de treino.
4. **Transformação (`ColumnTransformer` + `Pipeline`):** Encapsulamento do pré-processamento (tratamento de faltantes condicionais, `OrdinalEncoder` para escolaridade/senioridade, `OneHotEncoder(handle_unknown="ignore")` para variáveis nominais e `StandardScaler` para numéricas) ajustado estritamente nos dados de treino.
5. **Modelagem, Validação e Limites:** Comparação entre linha de base (`DummyClassifier`) e algoritmos de classificação via validação cruzada estratificada (`StratifiedKFold`), ajuste de hiperparâmetros (`RandomizedSearchCV`), avaliação única no teste (analisando acerto exato, acurácia adjacente $\pm 1$ faixa e MAE ordinal), registro de experimentos que não funcionaram e análise crítica dos limites de causalidade.

---

## 📁 4. Estrutura do Repositório

```text
├── data/
│   ├── raw/                                # Arquivo CSV original (State_of_Data_Brazil_2024_2025.csv)
│   └── processed/                          # Base saneada e tipada (4.861 registros válidos)
├── notebooks/
│   ├── 01_limpeza_higienizacao_dados.ipynb # Normalização de schema, filtragem e tipagem
│   ├── 02_analise_exploratoria_eda.ipynb   # Estatística descritiva e análise multivariada
│   └── 03_modelagem_preditiva_salarios.ipynb # Split, ColumnTransformer, CV, Tuning e Teste
├── docs/
│   └── index.html                          # Documentação técnica interativa do projeto
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🚀 5. Como Executar o Projeto

### Opção A: Execução Direta no Google Colab (Recomendado)

1. Clique no selo **"Open in Colab"** no topo deste documento (ou abra o notebook diretamente via GitHub no Colab).
2. No menu superior do Colab, selecione **Ambiente de execução > Executar tudo** (`Ctrl + F9`).
3. O notebook carrega os dados, executa todas as etapas de ETL, gera os gráficos e reproduz os resultados dos modelos automaticamente.

### Opção B: Execução Local (VS Code / Jupyter)

```bash
# 1. Clonar o repositório
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
cd SEU-REPOSITORIO

# 2. Criar ambiente virtual e instalar dependências
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

pip install -r requirements.txt

# 3. Abrir o notebook no VS Code ou Jupyter Lab
jupyter lab notebooks/03_modelagem_preditiva_salarios.ipynb
```