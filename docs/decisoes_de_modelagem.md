# Decisões de modelagem (star schema)

Projeto: Acidentes em Rodovias Federais (PRF) | Autora: Renata Teixeira de Jesus

Diagrama: [`modelo_dimensional.png`](../imgs/modelo_dimensional.png)

## 1. Granularidade da tabela fato

**1 linha = 1 acidente** (versão "agrupado por ocorrência", `datatran`).

Por quê:

- O KPI principal é *Total de acidentes*. Com 1 linha por acidente, ele é a contagem de linhas.
- Cada linha do arquivo já descreve o acidente inteiro (`pessoas`, `veiculos` e `mortos` são totais do acidente), então não faz sentido descer para pessoa ou veículo.
- Descartei a versão "todas as causas e tipos": nela o mesmo acidente aparece em várias linhas (uma por causa ou tipo) e a contagem ficaria inflada.
- O `id` não se repete em nenhum dos 4 arquivos (274.709 acidentes, 0 duplicados), o que confirma que ele identifica um acidente.

## 2. Tabelas do modelo

| Tabela | Tipo | Linhas | Criada em | Chave |
|---|---|---|---|---|
| Fato_Acidente | Fato | 274.709 | Power Query | `id_acidente` |
| Dim_Calendario | Dimensão (tempo) | 1 por dia, 2023 a 2026 | DAX | `SK_Data` |
| Dim_Hora | Dimensão | 24 | DAX | `SK_Hora` |
| Dim_Local | Dimensão | 4.383 | Power Query | `SK_Local` |
| Dim_Tipo_Acidente | Dimensão | 2.142 | Power Query | `SK_Tipo_Acidente` |
| Dim_Condicoes | Dimensão | 13.923 | Power Query | `SK_Condicoes` |
| Medidas | Tabela de medidas | 0 | DAX | n/a |

**Colunas da fato (18):** `id_acidente`, `SK_Data`, `SK_Hora`, `SK_Local`, `SK_Tipo_Acidente`, `SK_Condicoes`, `pessoas`, `mortos`, `feridos_leves`, `feridos_graves`, `feridos`, `ilesos`, `ignorados`, `veiculos`, `flag_fatal`, `km`, `latitude`, `longitude`.

## 3. Decisões e justificativas

### 3.1 O que virou fato e o que virou dimensão
Tudo que é **número que se soma** (mortos, feridos, veículos...) ficou na fato. Tudo que é **descrição para filtrar ou agrupar** (onde, quando, que tipo de acidente, em que condição) virou dimensão. Isso responde diretamente à pergunta de negócio: onde, quando e em que condições.

### 3.2 `km` ficou na fato
Combinando UF, município, BR, regional, delegacia, UOP **e km**, a Dim_Local teria 108.408 linhas, quase metade da fato, o que deixa de ser uma dimensão enxuta. Sem o km são **4.383**. Por isso o `km` fica na fato, como atributo do acidente.

### 3.3 Hierarquia de Dim_Local
Nos dados, cada UOP pertence a uma única delegacia e cada delegacia a uma única regional, mas a **regional não pertence a uma só UF** (há regionais ligadas a mais de uma UF, além de valores como `DG` e `UniPRF` que não representam uma UF). Há também nomes de município repetidos em mais de uma UF. Por isso a UF é mantida como coluna própria (é ela que o RLS usa), e não declarei uma hierarquia UF > regional.

### 3.4 Dim_Hora separada de Dim_Calendario
A pergunta de negócio fala de **horários**. Separar a hora (24 linhas) da data evita um calendário com granularidade de hora e permite analisar a faixa horária de forma independente do dia.

### 3.5 `fase_dia` em Dim_Condicoes, e não em Dim_Hora
A fase do dia **não é função da hora**: por exemplo, às 5h aparecem acidentes classificados como Amanhecer, Plena Noite e Pleno dia. Ela depende da posição do sol na ocorrência, então é uma condição do acidente. É também a coluna usada no KPI de acidentes noturnos (`fase_dia = "Plena Noite"`).

### 3.6 Dim_Tipo_Acidente inclui a causa (desnormalização)
Juntei `causa_acidente`, `tipo_acidente` e `classificacao_acidente` em uma dimensão só (2.142 combinações). A alternativa seria uma dimensão separada para a causa. Escolhi uma só para manter o modelo simples e com menos relacionamentos; a análise por causa continua possível pela coluna `causa_acidente`. O custo é uma dimensão maior.

### 3.7 Dim_Condicoes
Agrupa clima, fase do dia, tipo de pista, traçado, sentido da via e uso do solo. Não é uma dimensão pequena: o `tracado_via` sozinho tem muitas combinações (valores compostos como "Aclive;Reta"), e o conjunto chega a 13.923 combinações. Mantive o traçado como texto original, sem dividi-lo em indicadores, para simplificar. Fica como possível melhoria.

### 3.8 Causa não foi padronizada em categorias
A coluna `causa_acidente` tem 76 valores ao longo dos 4 anos, com versões antigas e grafias duplicadas. Neste projeto os valores foram mantidos como vêm da fonte. Agrupá-los em categorias (fator humano, veículo, via, ambiente) ficou como melhoria futura.

### 3.9 Surrogate keys e chave composta
- **Dim_Local, Dim_Tipo_Acidente e Dim_Condicoes:** chave substituta (`SK_*`, inteiro, criada por coluna de índice depois de remover duplicatas). A chave natural seria uma combinação de 3 a 6 colunas de texto, algumas com nulos, e o merge por várias colunas mostrou-se frágil. Por isso criei, no Power Query, uma **coluna-chave de texto** (`chave_local`, `chave_tipo`, `chave_condicoes`), que junta as colunas com o separador `|` e troca nulos por `ND`. O merge entre fato e dimensão usa **uma coluna só**. As colunas `chave_*` ficam ocultas no modelo.
- **Dim_Calendario:** `SK_Data` no formato AAAAMMDD (ex.: 20260101).
- **Dim_Hora:** `SK_Hora` de 0 a 23.
- **Fato_Acidente:** mantém o `id` original como `id_acidente`.

### 3.10 Relacionamentos
Todos **1 (dimensão) para N (fato)**, com **filtro em direção única** (da dimensão para a fato), todos ativos. Não há relacionamentos muitos-para-muitos nem bidirecionais, o que evita ambiguidade e problemas com RLS.

### 3.11 Nulos
Nulos em `regional`, `delegacia` e `uop` (e em `classificacao_acidente`, em poucos registros) aparecem como **"Não informado"** nas dimensões, para nenhuma linha da fato ficar sem par e o RLS não perder acidentes.

### 3.12 Total de pessoas não é recalculado
Em cerca de 5% das linhas, `pessoas` não bate com a soma de mortos + feridos leves + feridos graves + ilesos + ignorados. Usei `pessoas` como vem da fonte, sem recalcular.

### 3.13 Padrão de nomes
Colunas em `snake_case`. Chaves substitutas com prefixo `SK_` (exceção documentada). Tabelas com prefixo `Dim_` e `Fato_`.

## 4. Limitações

- 2026 é parcial (jan a out); comparações entre anos usam sempre o mesmo intervalo.
- Não há extensão das rodovias na base, então indicadores "por km" ficam fora do escopo.
- Dim_Condicoes e Dim_Tipo_Acidente são dimensões grandes para o que representam, em troca de um modelo com poucas tabelas.
