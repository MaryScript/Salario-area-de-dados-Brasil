## Estudo de **ETL (Extract, Transform, Load), Análise Exploratória e Modelagem Preditiva** desenvolvido como trabalho final da disciplina **Bases 5 – Ciência de Dados** (UnDF – 2026.2), sob orientação do **Prof. Douglas Braga**.

---

## 🎯 1. O Problema e a Pergunta de Negócio

O projeto resolve um problema de **classificação multiclasse ordenada** a partir de dados reais do mercado brasileiro de tecnologia e dados:

* **Pergunta central:** *Em qual das 13 faixas salariais mensais ordenadas se enquadra um profissional da área de dados no Brasil?*
* **Momento da previsão:** No ato do preenchimento da pesquisa (ou em cenários de mapeamento de mercado/RH), conhecendo-se o perfil demográfico, formação, cargo, senioridade, localização, setor de atuação e stack tecnológica do profissional, sem acesso direto à sua remuneração.
* **Unidade de análise (1 linha):** Cada registro representa a resposta individual de um profissional participante da pesquisa.
* **Variável-alvo (`target`):** Faixa salarial mensal reportada (13 classes ordenadas).

---

## 🗄️ 2. Fonte de Dados (Extract)

Os dados provêm da pesquisa **State of Data Brazil 2024–2025**, conduzida pela comunidade **Data Hackers** e disponibilizada publicamente no Kaggle:
* **Dataset:** [State of Data Brazil 2024–2025 (Kaggle)](https://www.kaggle.com/datasets/datahackers/state-of-data-brazil-20242025)
* **Volume:** ~5.000 respostas estruturadas em 8 blocos temáticos do questionário:
  1. *Parte 1 – Dados demográficos*
  2. *Parte 2 – Dados sobre carreira (contém a variável-alvo)*
  3. *Parte 3 – Desafios dos gestores de times de dados (condicional a cargos de gestão)*
  4. *Parte 4 – Conhecimentos na área de dados (linguagens, ferramentas e nuvem)*
  5. *Parte 5 – Objetivos na área de dados*
  6. *Parte 6 – Conhecimentos em Engenharia de Dados (DE) (condicional à trilha)*
  7. *Parte 7 – Conhecimentos em Análise de Dados (DA) (condicional à trilha)*
  8. *Parte 8 – Conhecimentos em Ciência de Dados (DS) (condicional à trilha)*

---

## ⚙️ 3. Arquitetura do Pipeline (ETL & Machine Learning)

O fluxo foi desenhado para garantir **rastreabilidade, reprodutibilidade e ausência total de vazamento de dados (*data leakage*)**:

```text
[Extract: CSV Kaggle] 
       │
       ▼
[Sanitização Inicial & Schema] ──► Correção de tipos na leitura + remoção de colunas com vazamento
       │
       ▼
[Split Estratificado 80/20] ────► Separação única (Treino vs. Teste) antes da exploração visual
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
[Avaliação Final no Teste] ─────► Execução única, métricas na unidade do problema e matriz de erro
Etapas Detalhadas do Estudo
Extração e Saneamento de Tipos: Leitura do arquivo bruto, correção de tipagens interpretadas incorretamente na importação (ex.: faixas ordinais e variáveis numéricas lidas como texto) e verificação de duplicatas e inconsistências.

Prevenção de Vazamento (Data Leakage): Remoção de colunas que carregam informação direta ou indireta sobre a remuneração e divisão estratificada (train_test_split) garantindo zero sobreposição entre treino e teste.

Análise Exploratória (EDA): Mapeamento da taxonomia estatística (numérica contínua/discreta; categórica nominal, ordinal e binária), diagnóstico de valores ausentes estruturais (pulos condicionais entre as 8 partes do formulário) e visualizações descritivas com conclusões documentadas exclusivamente no conjunto de treino.

Transformação (ColumnTransformer + Pipeline): Encapsulamento do pré-processamento (tratamento de faltantes condicionais, OrdinalEncoder para escolaridade/senioridade, OneHotEncoder para variáveis nominais e escalonamento) ajustado estritamente nos dados de treino.

Modelagem, Validação e Limites: Comparação entre linha de base (DummyClassifier) e algoritmos de classificação via validação cruzada estratificada, ajuste de hiperparâmetros, avaliação única no teste (analisando acerto exato e erro por faixas salariais vizinhas), registro de experimentos que não funcionaram e análise crítica dos limites de causalidade.

📁 4. Estrutura do Repositório
Plaintext
├── data/
│   └── raw/                  # Arquivo CSV original (ou script/link de carregamento)
├── notebooks/
│   └── pipeline_etl_salarios_dados.ipynb   # Notebook principal (roda de ponta a ponta)
├── presentation/
│   └── seminario_salarios_dados.pdf        # Slides da apresentação (15 min)
├── .gitignore
├── requirements.txt
└── README.md
🚀 5. Como Executar o Projeto
Opção A: Execução Direta no Google Colab (Recomendado)
Clique no selo "Open in Colab" no topo deste documento.

No menu superior do Colab, selecione Ambiente de execução > Executar tudo (Ctrl + F9).

O notebook carrega os dados, executa todas as etapas de ETL, gera os gráficos e reproduz os resultados dos modelos automaticamente.

Opção B: Execução Local (VS Code / Jupyter)
Bash
# 1. Clonar o repositório
git clone [https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git](https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git)
cd SEU-REPOSITORIO

# 2. Criar ambiente virtual e instalar dependências
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

pip install -r requirements.txt

# 3. Abrir o notebook no VS Code ou Jupyter Lab
jupyter lab notebooks/pipeline_etl_salarios_dados.ipynb
