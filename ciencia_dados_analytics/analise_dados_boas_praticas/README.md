**Pontifícia Universidade Católica do Rio de Janeiro (PUC-Rio)**  
**Autor:** Carlos Eduardo Pereira Viana
**Matrícula:** 4052026000806  

**Data:** Dezembro/2026
<br><br>
<br><br>

# Observatório de Dados dos Entregadores por Aplicativo — Módulo II

## Rendimentos, jornadas e proteção social: uma análise exploratória do trabalho por plataformas digitais no Brasil

---

## 1. Apresentação

Este projeto constitui o segundo módulo do Observatório de Dados dos Entregadores por Aplicativo, iniciativa voltada à organização, ao tratamento e à análise de informações estatísticas sobre o trabalho mediado por plataformas digitais no Brasil.

Em continuidade ao MVP desenvolvido na disciplina de Engenharia de Dados, esta etapa concentra-se na análise exploratória das condições de trabalho dos entregadores plataformizados, considerando suas características sociodemográficas, jornadas, rendimentos e contribuição previdenciária.

A investigação procura estabelecer possibilidades de articulação entre a Ciência de Dados e as Ciências Sociais, mobilizando informações quantitativas para a compreensão das experiências laborais dos trabalhadores.

## 2. Objetivos

O objetivo geral consiste em investigar as particularidades das condições de trabalho dos entregadores plataformizados em relação aos demais trabalhadores ocupados e aos demais trabalhadores por conta própria.

A investigação está organizada em cinco dimensões:

- H1 — Jornada de trabalho;
- H2 — Rendimento mensal;
- H3 — Rendimento por hora trabalhada;
- H4 — Contribuição previdenciária;
- H5 — Características sociodemográficas.

## 3. Fonte e abrangência dos dados

Foram utilizados os microdados da Pesquisa Nacional por Amostra de Domicílios Contínua (PNAD Contínua), produzida pelo Instituto Brasileiro de Geografia e Estatística (IBGE).

Os períodos selecionados correspondem à disponibilização dos módulos suplementares sobre trabalho por meio de plataformas digitais:

- Quarto trimestre de 2022;
- Terceiro trimestre de 2024.

### Dimensões da base

| Indicador | Quantidade |
|---|---:|
| Registros amostrais de 2022 | 478.091 |
| Registros amostrais de 2024 | 479.778 |
| Total de registros | 957.869 |
| Pessoas ocupadas | 419.753 |
| Variáveis originais selecionadas | 20 |
| Variáveis construídas na preparação | 7 |
| Total de variáveis da base consolidada | 27 |

### Grupos analíticos

| Grupo | 2022 | 2024 |
|---|---:|---:|
| Entregadores plataformizados | 691 | 778 |
| Demais ocupados | 205.598 | 212.686 |
| Demais trabalhadores por conta própria | 57.486 | 57.281 |

Os quantitativos correspondem aos registros amostrais. As estimativas populacionais e as estatísticas descritivas ponderadas utilizam os pesos disponibilizados pelo IBGE.

Os demais trabalhadores por conta própria constituem um subconjunto dos demais ocupados.

## 4. Metodologia

O desenvolvimento do projeto compreendeu as seguintes etapas:

1. Extração dos microdados originais;
2. Seleção e padronização das variáveis;
3. Consolidação dos períodos investigados;
4. Construção dos indicadores de identificação dos grupos;
5. Correção monetária dos rendimentos;
6. Diagnóstico da qualidade dos dados;
7. Análise exploratória e visualização;
8. Comparação de alternativas metodológicas;
9. Verificação da integridade das bases;
10. Sistematização e interpretação dos resultados.

Os entregadores plataformizados foram identificados mediante a ocorrência simultânea das condições S140093 = 1 e SD14001 = 1.

Essa classificação constitui uma delimitação operacional da investigação, não correspondendo necessariamente ao exercício exclusivo da ocupação de entregador.

Os rendimentos foram corrigidos monetariamente mediante os deflatores habituais disponibilizados pelo IBGE, adotando-se como referência comum os preços do terceiro trimestre de 2026.

## 5. Decisões metodológicas

Foram documentadas cinco decisões metodológicas, acompanhadas de comparações quantitativas entre procedimentos alternativos.

| Decisão | Procedimentos comparados | Alternativa adotada |
|---|---|---|
| D1 — Ponderação | Estatísticas ponderadas e não ponderadas | Utilização dos pesos amostrais |
| D2 — Valores ausentes | Exclusão por casos completos e disponibilidade por variável | Preservação dos registros disponíveis |
| D3 — Valores extremos | Manutenção, exclusão e limitação pelo percentil 99 | Manutenção dos valores originais e análise de sensibilidade |
| D4 — Correção monetária | Rendimentos nominais e reais | Rendimentos reais em referência monetária comum |
| D5 — Rendimento por hora | Razão entre médias e média das razões individuais | Cálculo individual seguido de ponderação amostral |

## 6. Principais resultados

### Indicadores dos entregadores plataformizados

| Indicador | 2022 | 2024 |
|---|---:|---:|
| Jornada semanal média no trabalho principal | 46,16 h | 46,37 h |
| Rendimento mensal médio real | R$ 3.321,24 | R$ 3.642,23 |
| Rendimento mensal mediano real | R$ 2.351,01 | R$ 2.627,09 |
| Rendimento médio real por hora | R$ 18,11 | R$ 20,01 |
| Contribuição previdenciária | 40,59% | 43,68% |
| Proporção de homens | 75,99% | 76,71% |
| Proporção de trabalhadores por conta própria | 75,01% | 75,48% |

Os valores monetários estão expressos a preços do terceiro trimestre de 2026.

A investigação identificou que os entregadores plataformizados apresentam jornadas médias mais extensas e rendimentos mensais médios superiores aos dos demais ocupados nos dois períodos examinados.

Entretanto, a incorporação das jornadas ao cálculo dos rendimentos modifica essa relação: os rendimentos médios por hora dos entregadores são inferiores aos observados entre os demais ocupados.

Os resultados também evidenciam particularidades relacionadas à contribuição previdenciária e à distribuição dos rendimentos segundo características sociodemográficas.

## 7. Qualidade e integridade dos dados

O projeto contempla:

- 14 visualizações acompanhadas de interpretações;
- Cinco perguntas de investigação;
- Cinco decisões metodológicas fundamentadas;
- Análises de sensibilidade aos valores extremos;
- Preservação dos valores ausentes;
- Preservação das bases de referência;
- 22 verificações de integridade aprovadas.

Não foram desenvolvidos modelos preditivos, considerando a natureza descritiva e exploratória da investigação.

## 8. Estrutura do projeto

    analise_dados_boas_praticas/
    ├── README.md
    ├── 04_extracao_pnad_mvp_analise_dados.ipynb
    ├── pnad_entregadores_2022_2024.parquet
    └── mvp_analise_dados_entregadores.ipynb

| Arquivo | Finalidade |
|---|---|
| README.md | Apresentação e documentação do projeto |
| 04_extracao_pnad_mvp_analise_dados.ipynb | Extração, padronização, consolidação e preparação dos microdados |
| pnad_entregadores_2022_2024.parquet | Base analítica consolidada |
| mvp_analise_dados_entregadores.ipynb | Notebook principal, contendo a análise exploratória e as decisões metodológicas |

## 9. Reprodutibilidade

O notebook principal foi desenvolvido no Google Colab e utiliza a linguagem Python.

### Bibliotecas utilizadas

- Pandas;
- NumPy;
- Matplotlib;
- Seaborn;
- PyArrow.

### Instruções de execução

1. Acessar o notebook principal pelo link abaixo.
2. Abrir o arquivo no Google Colab.
3. Executar as células sequencialmente ou utilizar a opção Executar tudo.
4. Aguardar o carregamento da base e a geração dos resultados.

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/caduviana-stats/dados_analytics_pucrj/blob/main/ciencia_dados_analytics/analise_dados_boas_praticas/mvp_analise_dados_entregadores.ipynb)

A base analítica é carregada diretamente do repositório GitHub, dispensando o download manual dos microdados originais e a repetição das etapas de preparação.

O notebook auxiliar documenta o processamento dos arquivos originais e depende da organização dos arquivos de entrada conforme os caminhos nele especificados.

## 10. Limitações

As comparações possuem caráter descritivo e exploratório.

Embora sejam utilizadas estimativas ponderadas, não foram realizados procedimentos inferenciais que incorporassem a totalidade do desenho amostral complexo da PNAD Contínua.

As particularidades dos instrumentos de investigação de 2022 e 2024 recomendam cautela quanto à comparabilidade temporal dos resultados.

A contribuição previdenciária refere-se a qualquer trabalho exercido pelo indivíduo, não podendo ser atribuída exclusivamente à atividade mediada por plataformas.

Os resultados não permitem estabelecer relações causais ou mensurar individualmente os custos operacionais associados à realização das entregas.

## 11. Continuidade do projeto

O Observatório de Dados dos Entregadores por Aplicativo está organizado como uma iniciativa modular de investigação.

| Módulo | Área | Situação |
|---|---|---|
| I | Engenharia de Dados | Concluído |
| II | Análise de Dados e Boas Práticas | Desenvolvido |
| III | Machine Learning e Analytics | Desenvolvimento futuro |

A continuidade da investigação poderá contemplar o aprofundamento das classificações ocupacionais, a incorporação de procedimentos estatísticos inferenciais e a articulação dos resultados quantitativos com investigações etnográficas sobre o trabalho mediado por plataformas digitais.

## 12. Fontes e referências

- [IBGE — PNAD Contínua](https://www.ibge.gov.br/estatisticas/sociais/trabalho/17270-pnad-continua.html)
- [IBGE — Microdados e documentação técnica](https://ftp.ibge.gov.br/Trabalho_e_Rendimento/Pesquisa_Nacional_por_Amostra_de_Domicilios_continua/)
- [Módulo I — Engenharia de Dados](../engenharia_dados/)

## Autor

**Carlos Eduardo Pereira Viana**

- [Currículo Lattes](https://lattes.cnpq.br/4067031081480361)
- [LinkedIn](https://www.linkedin.com/in/carloseduardoviana/)
- [GitHub](https://github.com/caduviana-stats)
