# Definição do problema de negócio

Projeto Final de BI II | Autora: Renata Teixeira de Jesus (trabalho individual, autorizado pelo professor)

## 1. Contexto

Atuo como analista de Business Intelligence da **Diretoria de Operações da Polícia Rodoviária Federal (PRF)**. A PRF registra cada acidente ocorrido nas rodovias federais e publica esses boletins como dados abertos. Entre 2023 e outubro de 2026, foram registrados **mais de 274 mil acidentes**.

No período de janeiro a outubro, o número de acidentes passou de **55.560 em 2023 para 61.212 em 2026**, enquanto a taxa de letalidade permaneceu praticamente estável, entre **8,3 e 8,4 mortos a cada 100 acidentes**. Isso mostra que o problema não está só no volume, mas em **onde, quando e em que condições** os acidentes se tornam fatais. Hoje essa informação não está organizada de forma que a gestão consiga agir sobre ela.

## 2. Problema de negócio

> **Em quais trechos, horários e condições se concentram os acidentes mais graves, e onde reforçar o policiamento e a sinalização para reduzir o número de mortes?**

## 3. Stakeholders

| Quem | O que precisa |
|---|---|
| **Diretor de operações** | Visão nacional para decidir a alocação de efetivo e priorizar ações de prevenção. |
| **Superintendentes regionais** | Enxergar apenas a realidade da sua UF (controle de acesso por UF, via RLS), para planejar fiscalização local. |

## 4. Hipóteses iniciais

1. A letalidade é maior **à noite** e em **pista simples**.
2. Um conjunto reduzido de **causas** e de **trechos rodoviários** concentra uma parcela significativa das mortes registradas.

## 5. Solução proposta

Construir um modelo dimensional (star schema) a partir da base de acidentes por ocorrência (1 linha = 1 acidente), com dimensões de local, tipo de acidente (que inclui a causa), condições da via (que incluem o traçado), hora e calendário. Sobre ele, criar indicadores (total de acidentes, total de mortos, taxa de letalidade, percentual de acidentes fatais, percentual de acidentes noturnos e variação anual) e um dashboard com visão executiva e análise por trecho e condição. Os dados são tratados no Power Query e o acesso é segmentado por UF com Row-Level Security.

## 6. Critério de sucesso

O projeto entrega valor se o gestor conseguir, **em poucos minutos**, identificar os trechos e as condições mais críticos e comparar a evolução entre os anos, de modo a priorizar ações de fiscalização e prevenção onde elas têm maior potencial de salvar vidas.

## 7. Fonte dos dados

Polícia Rodoviária Federal, Dados Abertos (versão agrupada por ocorrência, `datatran`, 2023 a out/2026):
https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf

Kaggle: https://www.kaggle.com/datasets/renatatxr2/prf-acidentes-em-rodovias-federais-datatran

## 8. Documentos relacionados

- [`decisoes_de_modelagem.md`](decisoes_de_modelagem.md): como o modelo foi construído
- [`kpis_okrs.md`](kpis_okrs.md): indicadores e metas derivados deste problema
