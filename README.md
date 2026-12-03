# Acidentes em Rodovias Federais (PRF): Projeto Final de BI II
 
**Autora:** Renata Teixeira de Jesus
**Disciplina:** Projeto Final de BI II
**Ferramenta:** Power BI Desktop
**Tema:** Acidentes registrados pela Polícia Rodoviária Federal (PRF)
 
---
 
## 1. Visão geral
 
Este projeto analisa os acidentes registrados pela PRF nas rodovias federais brasileiras. O objetivo é transformar os dados brutos em um painel que apoie decisões sobre **gravidade** e **risco** dos acidentes, acompanhando indicadores (KPIs) e metas (OKRs) definidos para o período de janeiro a outubro de 2027.
 
### Problema de negócio
 
A taxa de letalidade dos acidentes ficou estável (entre 8,31 e 8,40 mortos por 100 acidentes nos períodos jan-out de 2023 a 2026), enquanto o volume de acidentes cresceu (+2,8% em 2026 contra 2025). Além disso, há indícios de que o risco é maior à noite. O painel ajuda a responder:
 
- Quantos acidentes e mortes ocorrem, e como isso evolui em relação ao ano anterior?
- Quão graves são os acidentes (letalidade e % de acidentes fatais)?
- Quando, onde e por que os acidentes acontecem (fase do dia, causa, tipo, UF, BR, município)?
 
---
 
## 2. Estrutura do repositório
 
> Ajuste os nomes das pastas e arquivos conforme o seu repositório.
 
```
.
├── README.md
├── Projeto_Final_BI.pbix          # relatório Power BI
├── data/                          # dados de origem (acidentes PRF)
└── docs/
    ├── KPIs_OKRs.md               # KPIs, metas e OKRs
    ├── RLS.md                     # Row-Level Security
    ├── DASHBOARD.md               # descrição das páginas do painel
    └── img/                       # prints (RLS e dashboard)
```
 
---
 
## 3. Dados
 
- **Fonte:** dados abertos de acidentes da PRF.
- **Período:** 2023 a outubro de 2026 (2026 é um ano parcial).
- **Regra de comparação:** como 2026 vai somente até outubro, **toda comparação entre anos usa o mesmo intervalo, jan a out**. No relatório isso é garantido por um filtro no nível do relatório (`mes_num` ≤ 10).
 
### Modelo de dados
 
Modelo em estrela, com uma tabela fato e dimensões:
 
| Tabela | Tipo | Descrição |
|---|---|---|
| `Fato_Acidentes` | Fato | Um registro por acidente (`id_acidente`, mortos, feridos, veículos, pessoas, fase do dia, causa, tipo etc.) |
| `Dim_Local` | Dimensão | UF, BR, km, município |
| `Dim_Tempo` | Dimensão | Data, ano, mês, dia da semana |
| `Medidas` | Tabela de medidas | Todas as medidas DAX do projeto |
 
Os relacionamentos vão das dimensões para a fato, com filtro em uma única direção (dimensão → fato).
 
> Se o seu modelo tiver outras tabelas ou nomes diferentes, atualize esta seção.
 
---
 
## 4. KPIs
 
Valores atuais referem-se a **jan-out/2026**; metas, a **jan-out/2027**.
 
| # | KPI | Fórmula | Atual | Meta |
|---|---|---|---|---|
| 1 | Total de acidentes | Contagem de `id_acidente` | 61.212 | ≤ 61.212 |
| 2 | Total de mortos | Soma de `mortos` | 5.140 | ≤ 4.880 |
| 3 | Taxa de letalidade | Mortos ÷ Acidentes × 100 | 8,40 | 8,0 |
| 4 | % de acidentes fatais | Acidentes com `mortos > 0` ÷ Acidentes | 7,2% | 6,8% |
| 5 | % de acidentes noturnos | Acidentes em "Plena Noite" ÷ Acidentes | 34,7% | 33% |
| 6 | Variação anual (YoY) | (Acidentes jan-out do ano ÷ jan-out do ano anterior) − 1 | +2,8% | ≤ 0% |
 
As metas são cerca de 5% melhores que o valor atual. Detalhes e justificativas de cada KPI estão em [`docs/KPIs_OKRs.md`](docs/KPIs_OKRs.md).
 
---
 
## 5. OKRs
 
Prazo dos Key Results: **out/2027**.
 
### OKR 1: Gravidade
**Objetivo:** reduzir a gravidade dos acidentes nas rodovias federais.
 
- **KR1:** reduzir a taxa de letalidade de 8,40 para 8,0.
- **KR2:** reduzir o % de acidentes fatais de 7,2% para 6,8%.
- **KR3:** reduzir o total de mortos em 5% (de 5.140 para cerca de 4.880).
 
### OKR 2: Volume e risco noturno
**Objetivo:** conter o crescimento dos acidentes e reduzir a exposição ao risco noturno.
 
- **KR1:** manter os acidentes de jan-out/2027 em no máximo 61.212 (variação ≤ 0%).
- **KR2:** reduzir o % de acidentes noturnos de cerca de 35% para 33%.
- **KR3:** reduzir em 5% o % de acidentes fatais noturnos (de 10,16% para cerca de 9,65%).
 
---
 
## 6. Medidas DAX
 
Todas as medidas ficam na tabela `Medidas`.
 
| Medida | Uso |
|---|---|
| `Total Acidentes` | KPI 1 |
| `Total Mortos` | KPI 2 |
| `Taxa de Letalidade %` | KPI 3 |
| `% Acidentes Fatais` | KPI 4 (usa `Acidentes Fatais`) |
| `% Acidentes Noturnos` | KPI 5 (usa `Acidentes Noturnos`) |
| `Variacao YoY %` | KPI 6 (usa `Acidentes Ano Anterior`) |
| `Acidentes Fatais Noturnos` | Base do KR3 do OKR 2 |
 
Exemplo das principais medidas:
 
```dax
Total Acidentes = DISTINCTCOUNT ( Fato_Acidentes[id_acidente] )
 
Total Mortos = SUM ( Fato_Acidentes[mortos] )
 
Taxa de Letalidade % = DIVIDE ( [Total Mortos], [Total Acidentes] ) * 100
 
% Acidentes Fatais = DIVIDE ( [Acidentes Fatais], [Total Acidentes] )
```
 
> Cole aqui as versões finais das suas medidas, caso tenham diferido dos exemplos acima.
 
---
 
## 7. Segurança em nível de linha (RLS)
 
Foram criados **2 papéis** que simulam perfis reais da estrutura da PRF.
 
| Papel | Tabela | Filtro DAX | Perfil |
|---|---|---|---|
| `Diretor` | - | (sem filtro) | Direção de operações: visão nacional, todas as UFs |
| `Superintendente_Go` | `Dim_Local` | `[uf] = "GO"` | Superintendência Regional de Goiás |
 
O filtro fica na dimensão `Dim_Local` e se propaga para a tabela fato por meio do relacionamento.
 
**Teste (Modelagem > Exibir como):**
 
| Papel | Resultado |
|---|---|
| `Superintendente_Go` | Apenas GO: 12.525 acidentes |
| `Diretor` | Todas as UFs: 274.709 acidentes |
 
![Teste Superintendente_Go](docs/img/rls_superintendente_go.png)
![Teste Diretor](docs/img/rls_diretor.png)
 
> Observações: no Power BI Desktop a RLS apenas simula o comportamento. Ela só tem efeito para usuários com papel atribuído no Power BI Service. As metas dos KPIs são nacionais, então a visão do superintendente é informativa. Documentação completa em [`docs/RLS.md`](docs/RLS.md).
 
---
 
## 8. Dashboard
 
O relatório tem **3 páginas**, cada uma com um propósito distinto.
 
### Página 1: Resumo Geral
Dá ao gestor, em uma olhada, a situação dos 6 KPIs e a tendência em relação ao ano anterior.
 
- 6 cartões com os KPIs da seção 4, com valor, meta e cor de status
- Gráfico de linhas: acidentes por mês, 2025 x 2026
- Barras: top 10 UFs em acidentes
 
![Resumo Geral](docs/img/pagina1_resumo_geral.png)
 
### Página 2: Causas e Perfil dos Acidentes
Explica por que e quando os acidentes acontecem e testa a hipótese de maior risco à noite.
 
- Risco por fase do dia (acidentes e % fatais)
- Principais causas (top 10)
- Tipos de acidente e mortos
- Acidentes por dia da semana
- Matriz UF x fase do dia (acidentes, mortos e letalidade)
 
![Causas e Perfil dos Acidentes](docs/img/pagina2_causas_perfil.png)
 
### Página 3: Mapa de Ocorrências
Mostra onde os acidentes se concentram e permite detalhar de UF até o registro individual.
 
- Mapa com a concentração de acidentes por local
- Matriz hierárquica UF > BR > município (drill-down)
- Tabela com os registros detalhados
 
![Mapa de Ocorrências](docs/img/pagina3_mapa_ocorrencias.png)
 
### Filtros (slicers)
 
Os slicers ficam na **mesma posição nas três páginas** e estão **sincronizados**:
 
- **Selecione o ano**
- **Selecione a UF**
- **Fase do dia**
 
### Boas práticas de design aplicadas
 
- Paleta enxuta: azul-escuro (base), cinza (apoio) e vermelho reservado para mortos e letalidade
- Alinhamento em grade e espaçamento uniforme
- Título em todos os visuais e números formatados (milhar, percentual, casas decimais)
- Menu de navegação entre as páginas
- Formatação condicional nos cartões (verde: meta atingida; vermelho: acima da meta)
 
Descrição detalhada em [`docs/DASHBOARD.md`](docs/DASHBOARD.md).
 
---
 
## 9. Como executar
 
1. Baixe ou clone este repositório.
2. Abra `Projeto_Final_BI.pbix` no **Power BI Desktop**.
3. Em **Transformar dados > Gerenciar parâmetros**, ajuste o parâmetro do caminho da pasta de dados para a pasta `data/` na sua máquina. Use o caminho completo, por exemplo:
   `C:\Users\SeuUsuario\Desktop\Projeto_final_BI\data\`
4. Clique em **Fechar e Aplicar** e depois em **Atualizar**.
5. Para testar a RLS: **Modelagem > Exibir como** e escolha `Diretor` ou `Superintendente_Go`.
 
---
 
## 10. Tecnologias
 
- Power BI Desktop (modelagem, DAX, visualização)
- Power Query (ETL)
- DAX (medidas e RLS)
- Git / GitHub (versionamento)
 
---
 
## 11. Documentação
 
| Documento | Conteúdo |
|---|---|
| [`docs/KPIs_OKRs.md`](docs/KPIs_OKRs.md) | KPIs, fórmulas, metas, justificativas e OKRs |
| [`docs/RLS.md`](docs/RLS.md) | Papéis, filtros DAX e testes de RLS |
| [`docs/DASHBOARD.md`](docs/DASHBOARD.md) | Descrição das páginas e dos filtros do painel |
 
---
 
## 12. Autora
 
**Renata Teixeira de Jesus**
Projeto Final de BI II