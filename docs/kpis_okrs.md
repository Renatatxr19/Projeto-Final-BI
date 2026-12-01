# KPIs e OKRs
 
Projeto Final de BI II | Autora: Renata Teixeira de Jesus
 
**Regra de comparação:** 2026 é um ano parcial (janeiro a outubro). Toda comparação entre anos usa o **mesmo intervalo, jan a out**. Os valores "atuais" abaixo são de jan a out/2026, e as metas se referem a jan a out/2027.
 
## 1. KPIs
 
| # | KPI | Fórmula | Unidade | Atual (jan-out/2026) | Meta (jan-out/2027) |
|---|---|---|---|---|---|
| 1 | Total de acidentes | Contagem de `id_acidente` | acidentes | 61.212 | ≤ 61.212 |
| 2 | Total de mortos | Soma de `mortos` | pessoas | 5.140 | ≤ 4.880 |
| 3 | Taxa de letalidade | Mortos ÷ Acidentes × 100 | mortos por 100 acidentes | 8,40 | 8,0 |
| 4 | % de acidentes fatais | Acidentes com `mortos > 0` ÷ Acidentes | % | 7,2% (4.398 acidentes) | 6,8% |
| 5 | % de acidentes noturnos | Acidentes com `fase_dia = "Plena Noite"` ÷ Acidentes | % | 34,7% (21.266 acidentes) | 33% |
| 6 | Variação anual (YoY) | (Acidentes jan-out do ano ÷ Acidentes jan-out do ano anterior) − 1 | % | +2,8% (2026 vs 2025) | ≤ 0% |
 
As metas são cerca de 5% melhores que o valor atual. A taxa de letalidade ficou entre 8,31 e 8,40 nos quatro períodos jan-out (2023 a 2026), então uma redução maior seria irreal.
 
**Coerência entre as metas:** se os acidentes ficarem em 61.212 e os mortos caírem para 4.880, a letalidade resultante é 4.880 ÷ 61.212 × 100 ≈ 7,97, que é a meta de 8,0.
 
### Justificativas
 
1. **Total de acidentes:** mede a exposição ao risco e o volume de ocorrências que a PRF precisa atender.
2. **Total de mortos:** é o resultado mais grave e o que a redução de acidentes busca evitar.
3. **Taxa de letalidade:** mostra quão graves são os acidentes, independente do volume. Responde diretamente ao problema de negócio (a letalidade está estável enquanto o volume cresce).
4. **% de acidentes fatais:** complementa a letalidade. A letalidade conta **pessoas** mortas; este KPI conta **acidentes** com morte (em 2026, 5.140 mortos em 4.398 acidentes fatais).
5. **% de acidentes noturnos:** apoia a hipótese de que o risco é maior à noite. Considera apenas `fase_dia = "Plena Noite"`; Anoitecer e Amanhecer ficam de fora.
6. **Variação anual:** o KPI 1 mostra o volume absoluto; este mostra a **tendência** em relação ao ano anterior, sempre sobre períodos iguais (jan-out).
## 2. OKRs
 
Prazo dos Key Results: **out/2027**, para comparar o mesmo intervalo (jan a out) de 2026.
 
### OKR 1: Gravidade
 
**Objective:** Reduzir a gravidade dos acidentes nas rodovias federais.
 
| KR | Key Result | KPI vinculado |
|---|---|---|
| KR1 | Reduzir a taxa de letalidade de 8,40 para 8,0 até out/2027 | KPI 3 |
| KR2 | Reduzir o % de acidentes fatais de 7,2% para 6,8% até out/2027 | KPI 4 |
| KR3 | Reduzir o total de mortos em 5%, de 5.140 para cerca de 4.880, até out/2027 | KPI 2 |
 
### OKR 2: Volume e risco noturno
 
**Objective:** Conter o crescimento dos acidentes e reduzir a exposição ao risco noturno.
 
| KR | Key Result | KPI vinculado |
|---|---|---|
| KR1 | Manter os acidentes de jan-out/2027 em no máximo 61.212 (variação ≤ 0%) | KPIs 1 e 6 |
| KR2 | Reduzir o % de acidentes noturnos de cerca de 35% para 33% até out/2027 | KPI 5 |
| KR3 | Reduzir em 5% o % de acidentes fatais noturnos, de 10,16% para cerca de 9,65%, até out/2027 | KPI 4 filtrado por noite |
 
**Valor inicial do KR3:** em 2026, dos 21.266 acidentes noturnos, 2.160 tiveram morte (10,16%). Para comparação, no total de acidentes são 7,2%.
 

 