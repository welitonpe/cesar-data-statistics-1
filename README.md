# Engenharia e Análise de Dados — 2026.1-A · Projeto Final

> **Disciplina:** Probabilidade e Estatística (Estatística II) — semestre 2026.1-A
> **Grupo 2**
> **Tema:** A crise global de saúde mental (2000 → presente) sob a ótica de probabilidade e estatística

Este repositório reúne o **projeto final** da disciplina. A proposta é aplicar os conceitos
vistos em aula — espaço amostral, probabilidade, probabilidade condicional, Teorema de Bayes,
variáveis aleatórias e medidas de tendência central/dispersão — sobre um conjunto de dados real,
respondendo a perguntas de pesquisa com Python (`pandas`, `numpy`, `matplotlib`, `scipy`).

---

## 👥 Integrantes (Grupo 2)

| Integrante |
|------------|
| Jurandir Juvino da Silva Filho |
| Tânia Regina Marçal Leite |
| Victor Nascimento Aguiar |
| Wellington Dos Santos Barbosa |

---

## 📊 Dataset

**Global Mental Health Crisis (2000 – Present)** — conjunto longitudinal e multipaís que cobre
prevalência de depressão/ansiedade, mortalidade por suicídio, capacidade do sistema de saúde
mental, qualidade das políticas públicas e índices derivados de carga (*burden*).
Fontes originais: **WHO Global Health Observatory (GHO)** e **IHME Global Burden of Disease**.
Licença: **CC0 — Domínio Público**.

- 🔗 **Dataset no Kaggle:** [global-mental-health-crisis-2000-present](https://www.kaggle.com/datasets/belbino/global-mental-health-crisis-2000-present?resource=download)
- 📓 **Notebook de análise (Google Colab):** [abrir no Colab](https://colab.research.google.com/drive/1zk5q4oNdeHlOozRGoc5dgeeJpMB3CWT9)

A cópia baixada fica em `kaggle/archive (1)/`. O download também é feito programaticamente no
notebook via `kagglehub.dataset_download("belbino/global-mental-health-crisis-2000-present")`.

### Arquivos do dataset (`kaggle/archive (1)/`)

| Arquivo | Conteúdo | Linhas (aprox.) |
|---------|----------|-----------------|
| `mental_health_panel.csv` | **Arquivo principal de análise** — painel consolidado com todas as métricas derivadas | ~4.000 |
| `prevalence.csv` | Prevalência (% padronizada por idade) de depressão + ansiedade por país × ano | ~3.000 |
| `suicide_rates.csv` | Taxa de suicídio por 100 mil hab., recorte por sexo e variação ano a ano | ~4.000 |
| `system_capacity.csv` | Psiquiatras, psicólogos, leitos e serviços ambulatoriais por 100 mil hab. | ~4.000 |
| `policy_financing.csv` | Flags de política/legislação, gasto em saúde mental (% do orçamento) e score de política | ~4.000 |
| `ml_features.csv` | Versão pronta para *machine learning*: defasagens (*lags*), janelas móveis, variações e *targets* | ~4.000 |

### Principais colunas (`mental_health_panel.csv`)

| Coluna | Descrição |
|--------|-----------|
| `country_code` / `country_name` | Código ISO-3166 (3 letras) e nome do país |
| `year` | Ano-calendário |
| `combined_prevalence_pct` | Soma da prevalência de depressão + ansiedade (% padronizada por idade) |
| `suicide_rate_per_100k` | Mortalidade por suicídio por 100 mil hab. (indicador ODS 3.4.2) |
| `suicide_rate_male_per_100k` / `suicide_rate_female_per_100k` | Taxa de suicídio por sexo |
| `psychiatrists_per_100k` / `psychologists_per_100k` | Profissionais de saúde mental por 100 mil hab. |
| `psychiatrist_gap` | Lacuna de psiquiatras (0 = no/acima do mínimo recomendado pela OMS) |
| `mh_policy_flag` / `mh_legislation_flag` | 1 = país possui política/legislação própria de saúde mental |
| `mh_expenditure_pct_health` | Gasto público em saúde mental como % do orçamento total de saúde |
| `burden_score_0_100` | Índice composto de carga (prevalência + suicídio + lacuna de psiquiatras), escala 0–100 |
| `crisis_flag` | 1 se `burden_score ≥ 70` **ou** `suicide_rate ≥ 15` por 100 mil — define "país em crise" |

> 📄 A descrição completa das colunas, *targets* de ML e marcos históricos está em
> [`kaggle/archive (1)/README.md`](./kaggle/archive%20(1)/README.md).

---

## ❓ Perguntas de pesquisa

As perguntas que norteiam a análise estão em [`perguntas.md`](./perguntas.md). Em resumo:

1. Ao sortear um país aleatório, qual a **probabilidade real** de ele estar em crise
   (`crisis_flag = 1`)? Essa chance aumentou dos anos 2000 para os anos 2010?
2. A taxa de suicídio mundial é equilibrada ou há **outliers** que distorcem a média?
3. Aumentar 1% o investimento em saúde mental tende a **reduzir** a taxa de suicídio? Em quanto?
4. Olhar apenas o número de psiquiatras por habitante basta para prever a situação de um país?
5. A prevalência média de ansiedade/depressão **subiu de fato** após a pandemia de COVID-19
   (2020+) frente a 2015–2019, ou a diferença é estatisticamente irrelevante?
6. Ter **legislação própria** de saúde mental (`mh_legislation_flag = 1`) faz diferença real
   nas taxas de suicídio?
7. Existe diferença matemática entre as taxas de suicídio de **homens e mulheres** ao longo dos anos?
8. Entre os países com **falta grave de psiquiatras**, qual a probabilidade (condicional) de
   também estarem em crise de saúde mental?

---

## 🗂️ Estrutura do repositório

```text
PyCharmMiscProject/
├── notebook.ipynb                 # Notebook de análise do grupo (carrega o dataset via kagglehub)
├── perguntas.md                   # Perguntas de pesquisa do projeto
├── integrantes.md                 # Lista dos integrantes do Grupo 2
├── requirements_backup.txt        # Snapshot das dependências do ambiente virtual
├── CLAUDE.md                      # Notas de orientação do projeto
│
├── exercicios/                    # Listas de exercícios da disciplina (PDFs)
│   ├── Exercício 01 - Espaço Amostral, Evento e Probabilidade Simples.pdf
│   ├── Exercício 02 - Probabilidade Condicional e Eventos Independentes.pdf
│   ├── Exercício 03 - Teorema de Bayes.pdf
│   └── Exercício 04 - Variáveis Aleatórias.pdf
│
├── kaggle/                        # Dataset baixado do Kaggle
│   └── archive (1)/               # 6 CSVs + README descritivo do dataset
│
├── slides/                        # Slides das aulas (PDFs, Aulas 01–08)
│
└── arquivo de desenvolvimento de exeplos do professor/
    ├── Dados_2026_1A.ipynb        # Notebook de exemplos do professor (originalmente em Colab)
    └── titanic.csv                # Dataset de apoio usado nos exemplos
```

### O que há em cada pasta

- **`exercicios/`** — listas de exercícios (em PDF) entregues ao longo do curso: espaço amostral
  e probabilidade simples, probabilidade condicional e eventos independentes, Teorema de Bayes e
  variáveis aleatórias.
- **`kaggle/archive (1)/`** — cópia local do dataset baixado do Kaggle, com os 6 arquivos `.csv`
  e o `README.md` original que documenta colunas, *targets* e fontes.
- **`slides/`** — material de aula do professor (Aulas 01 a 08), da apresentação inicial às
  medidas de tendência central e dispersão.
- **`arquivo de desenvolvimento de exeplos do professor/`** — notebooks e dados que **o professor
  usa em aula** para demonstrar, em Python e com as fórmulas matemáticas, os conceitos
  apresentados (ex.: análise do dataset Titanic). O `Dados_2026_1A.ipynb` foi escrito para o
  Google Colab; para rodá-lo localmente, troque a montagem do Google Drive e o caminho do CSV
  pelo `titanic.csv` que está nessa mesma pasta.

---

## ⚙️ Ambiente e instalação

Projeto em **Python 3.11.15**, com ambiente virtual em `.venv/`.

```bash
# 1. Ative o ambiente virtual
source .venv/bin/activate

# 2. (Opcional) recrie as dependências a partir do snapshot
pip install -r requirements_backup.txt
```

Pacotes principais já instalados: `pandas`, `numpy`, `matplotlib`, `scipy`, `kagglehub` e
`jupyterlab`.

---

## ▶️ Como executar os notebooks

```bash
# Abrir o JupyterLab no navegador
source .venv/bin/activate && jupyter lab
```

Para executar um notebook de ponta a ponta **sem abrir a interface** (modo não interativo):

```bash
source .venv/bin/activate && jupyter nbconvert --to notebook --execute notebook.ipynb
```

> O `notebook.ipynb` baixa o dataset automaticamente via `kagglehub`. Caso o download exija
> autenticação, configure suas credenciais do Kaggle (`~/.kaggle/kaggle.json`) ou utilize os
> arquivos já presentes em `kaggle/archive (1)/`.

---

## 📚 Conteúdo da disciplina

A progressão do curso (e dos materiais deste repositório) segue:

**Análise combinatória → espaço amostral e probabilidade simples → união/interseção/complemento →
probabilidade condicional e eventos independentes → Teorema de Bayes → variáveis aleatórias
(discretas e contínuas) → medidas de tendência central e dispersão.**
