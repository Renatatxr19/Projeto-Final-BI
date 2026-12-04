# Dashboard: Acidentes em Rodovias Federais (PRF)

Projeto Final de BI II | Autora: Renata Teixeira de Jesus

O relatório tem **3 páginas**, cada uma com um propósito distinto. Todas respeitam a regra de comparação do projeto: **jan a out** (filtro no nível do relatório com `mes_num` ≤ 10), já que 2026 é um ano parcial.

## Visão geral das páginas

| # | Página | Propósito |
|---|---|---|
| 1 | Resumo Geral | Mostrar a situação dos 6 KPIs e a tendência em relação ao ano anterior |
| 2 | Causas e Perfil dos Acidentes | Explicar por que e quando os acidentes acontecem |
| 3 | Mapa de Ocorrências | Mostrar onde os acidentes se concentram e detalhar até o registro |

---

## Página 1: Resumo Geral

**Propósito:** dar ao gestor, em uma olhada, a situação dos 6 KPIs definidos em [`kpis_okrs.md`](kpis_okrs.md) e a tendência em relação ao ano anterior.

| Visual | Título | Campos |
|---|---|---|
| Cartão | Total de acidentes | `Total Acidentes` |
| Cartão | Total de mortos | `Total Mortos` |
| Cartão | Taxa de letalidade | `Taxa de Letalidade %` |
| Cartão | % de acidentes fatais | `% Acidentes Fatais` |
| Cartão | % de acidentes noturnos | `% Acidentes Noturnos` |
| Cartão | Variação anual (YoY) | `Variacao YoY %` |
| Gráfico de linhas | Acidentes por mês, 2025 x 2026 | Eixo: mês; Valores: `Total Acidentes`; Legenda: ano |
| Gráfico de barras | Top 10 UFs em acidentes | Eixo: `uf`; Valores: `Total Acidentes` |

Os cartões exibem a meta logo abaixo do valor e usam formatação condicional (verde: meta atingida; vermelho: acima da meta).

![Resumo Geral](../imgs/pagina1_resumo_geral.png)

---

## Página 2: Causas e Perfil dos Acidentes

**Propósito:** explicar por que e quando os acidentes acontecem e testar a hipótese do OKR 2 de que o risco é maior à noite.

| Visual | Título | Campos |
|---|---|---|
| Colunas + linha | Risco por fase do dia | Eixo: `fase_dia`; Colunas: `Total Acidentes`; Linha: `% Acidentes Fatais` |
| Gráfico de barras | Principais causas (top 10) | `causa_acidente`, `Total Acidentes` |
| Gráfico de barras | Tipos de acidente e mortos | `tipo_acidente`, `Total Acidentes`, `Total Mortos` |
| Gráfico de colunas | Acidentes por dia da semana | `dia_semana`, `Total Acidentes` |
| Matriz | UF x fase do dia | Linhas: `uf`; Colunas: `fase_dia`; Valores: `Total Acidentes`, `Total Mortos`, `Taxa de Letalidade %` |

![Causas e Perfil dos Acidentes](../imgs/pagina2_causas_perfil.png)

---

## Página 3: Mapa de Ocorrências

**Propósito:** mostrar onde os acidentes se concentram e permitir detalhar de UF até o registro individual.

| Visual | Título | Campos |
|---|---|---|
| Mapa | Concentração de acidentes por local | Localização: `uf` / `municipio`; Tamanho: `Total Acidentes` |
| Matriz hierárquica | Detalhe por UF, BR e município | Linhas: `uf` > `br` > `municipio`; Valores: `Total Acidentes`, `Total Mortos`, `Taxa de Letalidade %` |
| Tabela | Registros detalhados | data, `uf`, `br`, `km`, `municipio`, `causa_acidente`, `tipo_acidente`, mortos, feridos |

A página permite detalhar de UF até município e registro individual por meio da matriz hierárquica (drill-down) e da tabela detalhada.

![Mapa de Ocorrências](../imgs/pagina3_mapa_ocorrencias.png)

---

## Filtros (slicers)

Os slicers ficam na **mesma posição nas três páginas** e estão **sincronizados** (Exibir > Sincronizar segmentações).

| Slicer | Título | Campo |
|---|---|---|
| Ano | Selecione o ano | `Dim_Tempo[ano]` |
| UF | Selecione a UF | `Dim_Local[uf]` |
| Fase do dia | Fase do dia | `Fato_Acidentes[fase_dia]` |

Além dos slicers, há um filtro no nível do relatório (`mes_num` ≤ 10) que garante a comparação jan-out entre os anos.

## Boas práticas de design

- **Paleta enxuta:** azul-escuro como base, cinza de apoio e vermelho reservado para mortos e letalidade.
- **Alinhamento em grade** com espaçamento uniforme entre os visuais.
- **Título claro** em todos os visuais.
- **Formatação de números:** milhar com ponto, percentuais com uma casa decimal e letalidade com duas casas.
- **Menu de navegação** entre as páginas.
- **Formatação condicional** nos cartões para indicar o status da meta.

## Segurança (RLS)

O relatório usa Row-Level Security com dois papéis, `Diretor` (visão nacional) e `Superintendente_Go` (apenas GO). Os cartões do superintendente mostram valores de Goiás, enquanto as metas são nacionais, então essa visão é informativa. Detalhes em [`rls.md`](rls.md).
