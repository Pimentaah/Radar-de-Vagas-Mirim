# Radar de Vagas Mirim — O mercado de tecnologia para quem está começando

## Sobre o projeto

O Radar de Vagas Mirim é um projeto de análise de dados que resolvi investigar quais conhecimentos, ferramentas e competências são mais pedidos em oportunidades de entrada no mercado de tecnologia brasileiro.

A ideia surgiu de uma dúvida que tive entre colegas de faculdade e alguns professores: **o que as empresas estão procurando mais em quem está começando na área de tecnologia?**

A partir de uma base de anúncios de emprego, o projeto pretende identificar padrões nas vagas, analisar as competências solicitadas e transformar os resultados em informações acessíveis para estudantes e pessoas que desejam ingressar no mercado.

## Objetivos

- Identificar os cargos de entrada mais presentes na base de dados.
- Investigar as competências técnicas mais mencionadas nas descrições das vagas.
- Analisar a presença de linguagens de programação, ferramentas, bancos de dados e plataformas.
- Identificar habilidades comportamentais mencionadas nos anúncios.
- Comparar as exigências entre diferentes áreas de tecnologia.
- Explorar informações sobre localização e modalidade de trabalho, quando disponíveis.
- Apresentar os resultados em um dashboard interativo no Power BI.

## Público-alvo

O projeto é direcionado principalmente a:

- Estudantes de cursos de tecnologia.
- Pessoas em busca do primeiro emprego na área.
- Profissionais em transição de carreira.
- Pessoas que desejam entender melhor as exigências de vagas de entrada.

## Fonte de dados

A análise utilizará inicialmente o dataset **Tech Skills Brasil**, baixei a base de dados no Hugging Face.

Fonte: https://huggingface.co/datasets/diasgarcia/tech-skills-br

O conjunto de dados reúne anúncios de vagas de tecnologia no Brasil, incluindo informações como título, empresa, descrição, área profissional, senioridade, localização e data de publicação.

A base possui um recorte focado principalmente a oportunidades de entrada, como estágio, aprendiz, trainee e júnior.

**Observação:** a cobertura da base não representa necessariamente todo o mercado de trabalho brasileiro. Os resultados serão interpretados considerando o período, as fontes e as limitações dos dados disponíveis.

## Ferramentas e tecnologias

| Ferramenta | Utilização |
|---|---|
| Python | Linguagem principal do projeto |
| Pandas | Importação da base, organização, limpeza e análise dos dados |
| PyArrow | Leitura dos arquivos Parquet |
| Regex | Identificação de padrões e competências nas descrições |
| Jupyter Notebook | Desenvolvimento e documentação das análises |
| Matplotlib | Criação de gráficos durante a análise exploratória |
| Power BI | Construção do dashboard final |
| Git e GitHub | Versionamento e compartilhamento do projeto |

## Metodologia de desenvolvimento

O projeto será desenvolvido em etapas:

1. **Conhecimento da base:** quero investigar a estrutura, as colunas, os tipos de dados e o período disponível.
2. **Análise exploratória:** compreender a distribuição dos registros e identificar possíveis problemas.
3. **Tratamento dos dados:** verificar valores ausentes, duplicidades, inconsistências e informações relevantes.
4. **Classificação das vagas:** organizar os cargos por áreas e níveis de experiência, respeitando as informações disponíveis.
5. **Extração de competências:** utilizar Pandas e expressões regulares (Regex) para encontrar ferramentas, linguagens e habilidades nas descrições.
6. **Análise dos resultados:** calcular frequências, percentuais e comparar competências entre os grupos de vagas.
7. **Visualização:** desenvolver gráficos e um dashboard interativo no Power BI.
8. **Documentação:** registrar decisões, critérios, limitações e conclusões.

## Estrutura do projeto

```text
radar-de-vagas/
│
├── data/
│   └── vagas.parquet
│
├── notebook/
│   └── principal.ipynb
│
├── docs/
│   └── metodologia.md
│
├── outputs/
│
├── .gitignore
├── README.md
└── requirements.txt
```

## Resultados esperados

No final, o meu objetivo é desenvolver uma análise que ajude estudantes e profissionais iniciantes a entender melhor as competências mais requisitadas nas oportunidades de entrada em tecnologia.

O resultado será apresentado por meio de um dashboard no Power BI, quero documentar todo o meu processo de análise e as principais conclusões.

## Status do projeto

**Ainda estou em desenvolvimento.**

Atualmente, o projeto está na etapa inicial de exploração e conhecimento da base de dados. As análises, os critérios de classificação e as visualizações serão desenvolvidos conforme o meu progresso.

---

Projeto acadêmico e independente, desenvolvido com finalidade de aprendizado e análise de dados.
