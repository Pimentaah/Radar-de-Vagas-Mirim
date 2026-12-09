# Radar de Vagas Mirim

🇧🇷 [Português](#-português) | 🇺🇸 [English](#-english)

# 🇧🇷 Português

## Sobre o projeto

O Radar de Vagas Mirim surgiu da minha curiosidade em entender melhor o que o mercado de tecnologia procura em quem está começando a carreira.

Quis investigar quais cargos aparecem com mais frequência, quais conhecimentos são exigidos pelas empresas e como essas exigências mudam de acordo com a senioridade e a região.

Com essa ideia, desenvolvi um projeto de análise de dados utilizando Python, Pandas e Power BI. A ideia foi trabalhar com uma base de vagas, organizar as informações e transformar os dados em análises que possam ajudar outras pessoas que também estão buscando a primeira oportunidade em tecnologia.

![Dashboard do Radar de Vagas](dashboard/Dashboard_Final.png)

## O que quero descobrir com o projeto?

- Quais cargos aparecem com mais frequência nas vagas de entrada em TI?
- Quais habilidades e ferramentas são mais pedidas pelas empresas?
- O que muda entre vagas de Aprendiz, Estágio, Trainee e Júnior?
- Quais são as principais diferenças entre o mercado geral de TI e a área de Dados?
- Como as vagas estão distribuídas entre as regiões e ao longo de 2026?

## Sobre os dados

Utilizei uma base bruta com 12.987 vagas de tecnologia, reunidas de plataformas como LinkedIn, Gupy, InfoJobs e outras.

O conjunto de dados contém informações como título da vaga, empresa, descrição, habilidades exigidas, senioridade, localização, modalidade de trabalho, data de publicação e fonte.

O foco da análise está nas oportunidades de entrada: Aprendiz, Estágio, Trainee e Júnior.

**Uma observação:** embora a base tenha registros de diferentes meses de 2026, a concentração de publicações está entre agosto e novembro. Isso é importante para interpretar os resultados, principalmente a evolução mensal das vagas.

## Como desenvolvi o projeto

Organizei o trabalho em algumas etapas, desde a exploração dos dados até a construção do dashboard.

### 1. Exploração e tratamento dos dados

**Arquivo:** `notebook/exploracao_base.ipynb`

Comecei conhecendo a base, verificando as colunas, identificando valores ausentes, registros duplicados e possíveis inconsistências.

Depois, utilizei Python e Pandas para preparar os dados para as análises:

- Padronizei textos e informações de localização.
- Separei cidade, estado e região.
- Identifiquei e removi vagas repetidas (mesmo cargo, empresa, local e senioridade), chegando a aproximadamente 10,6 mil registros.
- Classifiquei as vagas relacionadas à área de Dados utilizando termos presentes nos títulos.
- Organizei as habilidades exigidas em listas, facilitando a análise de cada competência.

No final, salvei a base tratada em formato Parquet para reutilizá-la nas próximas etapas.

### 2. Análise do mercado geral de TI

**Arquivo:** `notebook/mercado_entrada.ipynb`

Depois que tratei os dados, comecei a investigar o mercado de tecnologia como um todo.

Analisei os cargos mais frequentes, as habilidades mais solicitadas, as diferenças entre senioridades, a distribuição regional e o volume de vagas por mês.

Essa etapa também serviu de base para preparar os dados que seriam utilizados no Power BI.

### 3. Análise do mercado de Dados

**Arquivo:** `notebook/mercado_dados.ipynb`

Depois, separei as vagas relacionadas à área de Dados para entender melhor as exigências desse mercado.

O objetivo foi observar quais conhecimentos aparecem com mais frequência e como as exigências mudam entre as oportunidades de entrada.

### 4. Construção do dashboard

**Ferramenta:** Power BI

Por último, levei os dados tratados para o Power BI, utilizando duas tabelas relacionadas pelo identificador da vaga (`id_vaga`).

A ideia foi criar um painel interativo no qual seja possível explorar os resultados por mercado, período, senioridade, região e modalidade de trabalho.

O dashboard apresenta:

- Total de vagas analisadas.
- Quantidade de vagas com skills (habilidades) informadas.
- Cargos mais frequentes.
- Skills mais pedidas.
- Distribuição das vagas ao longo dos meses.

Também utilizei medidas DAX para calcular os indicadores e fazer com que os resultados mudem de acordo com os filtros selecionados.

## Alguns resultados encontrados

Durante a análise, alguns resultados chamaram minha atenção:

- As vagas relacionadas a Dados representam aproximadamente 7% do total analisado.
- Entre as vagas de Dados para Júnior, SQL aparece em aproximadamente 79% das oportunidades.
- Python aparece em cerca de 59%, seguido de Análise de Dados e Power BI.
- Analista de Dados Júnior é o cargo mais frequente dentro do recorte de Dados.
- No mercado geral, cargos de suporte técnico aparecem com bastante frequência, com destaque para Hardware e Redes de Computadores entre as habilidades solicitadas.

## Limitações da análise

Acredito que será importante considerar que os resultados representam apenas a base utilizada no projeto, e não todo o mercado de tecnologia brasileiro.

Alguns pontos merecem atenção:

- A coleta está concentrada entre agosto e novembro de 2026.
- Aproximadamente 100 vagas não possuem data de publicação informada.
- Algumas categorias, como Aprendiz, Trainee e a região Norte, possuem poucos registros.
- A identificação das vagas de Dados foi feita a partir dos títulos, então algumas oportunidades relacionadas à área podem não ter sido classificadas corretamente.

Essas limitações precisam ser consideradas na interpretação dos gráficos e percentuais.

## Estrutura do projeto

```text
Radar-de-Vagas-Mirim/
│
├── dashboard/
│   ├── dashboard.pbix
│   └── Dashboard_Final.png
│
├── data/
│   ├── processed/
│   │   ├── dashboard_skills.csv  # Tabela com skills e id
│   │   ├── dashboard_vagas.csv   # Tabela com as informações gerais
│   │   └── vagas_limpas.parquet  # Base de dados processada
│   │
│   └── raw/
│       └── vagas.parquet         # Base bruta
│
├── notebook/
│   ├── exploracao_base.ipynb
│   ├── mercado_entrada.ipynb
│   └── mercado_dados.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Como executar

1. Clone este repositório.
2. Instale as dependências com `pip install -r requirements.txt`.
3. Disponibilize a base original na pasta `data/raw/`.
4. Execute os notebooks nesta ordem:
   - `exploracao_base.ipynb`
   - `mercado_entrada.ipynb`
   - `mercado_dados.ipynb`
5. Para visualizar o dashboard, abra `dashboard/dashboard.pbix` no Power BI Desktop.

É necessário ter o `pyarrow` instalado para trabalhar com arquivos Parquet.

## Tecnologias utilizadas

- Python
- Pandas
- Jupyter Notebook
- Power BI
- DAX
- Git e GitHub

## Fonte dos dados

A base de dados utilizada neste projeto foi o dataset **Tech Skills Brasil**, disponibilizado no Hugging Face.

Fonte: https://huggingface.co/datasets/diasgarcia/tech-skills-br

## Autor

Pedro Henrique Silva Pimenta

---

# 🇺🇸 English

## About the project

Radar de Vagas Mirim started with my curiosity to better understand what the technology job market looks for in people who are just starting their careers.

I wanted to investigate which job positions appear most frequently, which skills companies require, and how these requirements change depending on seniority and region.

With this idea in mind, I developed a data analysis project using Python, Pandas, and Power BI. The goal was to work with a job postings dataset, organize the information, and turn the data into insights that could help other people who are also looking for their first opportunity in technology.

![Radar de Vagas Dashboard](dashboard/Dashboard_Final.png)

## What do I want to discover through this project?

- Which job positions appear most frequently in entry-level IT opportunities?
- Which skills and tools are most requested by companies?
- What changes between Apprentice, Internship, Trainee, and Junior positions?
- What are the main differences between the overall IT job market and the Data field?
- How are job opportunities distributed across regions and throughout 2026?

## About the data

I used a raw dataset containing 12,987 technology job postings collected from platforms such as LinkedIn, Gupy, InfoJobs, and others.

The dataset includes information such as job title, company, description, required skills, seniority, location, work arrangement, publication date, and source.

The analysis focuses on entry-level opportunities: Apprentice, Internship, Trainee, and Junior positions.

**One important note:** although the dataset contains records from different months of 2026, most job postings are concentrated between August and November. This is important when interpreting the results, especially the monthly distribution of job postings.

## How I developed the project

I organized the work into several stages, from data exploration to dashboard development.

### 1. Data exploration and cleaning

**File:** `notebook/exploracao_base.ipynb`

I started by getting to know the dataset, checking its columns, identifying missing values, duplicate records, and possible inconsistencies.

Then, I used Python and Pandas to prepare the data for analysis:

- Standardized text fields and location information.
- Separated city, state, and region.
- Identified and removed duplicate job postings (same job title, company, location, and seniority), resulting in approximately 10.6 thousand records.
- Classified job postings related to the Data field using terms found in their titles.
- Organized the required skills into lists, making it easier to analyze each competency.

Finally, I saved the cleaned dataset in Parquet format so it could be reused in the next stages.

### 2. General IT job market analysis

**File:** `notebook/mercado_entrada.ipynb`

After cleaning the data, I started investigating the technology job market as a whole.

I analyzed the most frequent job positions, the most requested skills, differences across seniority levels, regional distribution, and the number of job postings per month.

This stage also served as the foundation for preparing the data that would be used in Power BI.

### 3. Data job market analysis

**File:** `notebook/mercado_dados.ipynb`

Next, I separated the job postings related to the Data field to better understand the requirements of this market.

The goal was to observe which skills appear most frequently and how requirements change across entry-level opportunities.

### 4. Dashboard development

**Tool:** Power BI

Finally, I imported the cleaned data into Power BI, using two tables connected through the job posting identifier (`id_vaga`).

The idea was to create an interactive dashboard where users can explore the results by market, period, seniority, region, and work arrangement.

The dashboard displays:

- Total number of analyzed job postings.
- Number of job postings with reported skills.
- Most frequent job positions.
- Most requested skills.
- Distribution of job postings over the months.

I also used DAX measures to calculate the indicators and make the results change according to the selected filters.

## Some findings

During the analysis, a few results caught my attention:

- Job postings related to Data represent approximately 7% of the total dataset.
- Among Junior-level Data positions, SQL appears in approximately 79% of opportunities.
- Python appears in around 59%, followed by Data Analysis and Power BI.
- Junior Data Analyst is the most frequent job position within the Data subset.
- In the overall market, technical support positions appear quite frequently, with Hardware and Computer Networking standing out among the requested skills.

## Analysis limitations

It is important to consider that the results represent only the dataset used in this project, not the entire Brazilian technology job market.

Some points deserve attention:

- Data collection is concentrated between August and November 2026.
- Approximately 100 job postings do not have a reported publication date.
- Some categories, such as Apprentice, Trainee, and the North region, have relatively few records.
- Data-related job postings were identified based on their titles, so some opportunities related to the field may not have been classified correctly.

These limitations should be considered when interpreting the charts and percentages.

## Project structure

```text
Radar-de-Vagas-Mirim/
│
├── dashboard/
│   ├── dashboard.pbix
│   └── Dashboard_Final.png
│
├── data/
│   ├── processed/
│   │   ├── dashboard_skills.csv  # Table with skills and ID
│   │   ├── dashboard_vagas.csv   # Table with general information
│   │   └── vagas_limpas.parquet  # Processed dataset
│   │
│   └── raw/
│       └── vagas.parquet         # Raw dataset
│
├── notebook/
│   ├── exploracao_base.ipynb
│   ├── mercado_entrada.ipynb
│   └── mercado_dados.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```

## How to run the project

1. Clone this repository.
2. Install the dependencies using `pip install -r requirements.txt`.
3. Place the original dataset in the `data/raw/` folder.
4. Run the notebooks in the following order:
   - `exploracao_base.ipynb`
   - `mercado_entrada.ipynb`
   - `mercado_dados.ipynb`
5. To view the dashboard, open `dashboard/dashboard.pbix` using Power BI Desktop.

The `pyarrow` package is required to work with Parquet files.

## Technologies used

- Python
- Pandas
- Jupyter Notebook
- Power BI
- DAX
- Git and GitHub

## Data source

The dataset used in this project is **Tech Skills Brasil**, available on Hugging Face.

Source: https://huggingface.co/datasets/diasgarcia/tech-skills-br

## Author

Pedro Henrique Silva Pimenta