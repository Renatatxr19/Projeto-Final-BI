# Row-Level Security

| Papel | Tabela | Filtro DAX | Perfil |
|---|---|---|---|
| Diretor | Dim_Local | TRUE() | Diretor de operações: visão nacional |
| Superintendente_Go | Dim_Local | [uf] = "GO" | Superintendente regional de Goiás |

## Teste
Modelagem > Exibir como. Com Superintendente_Go, a tabela mostra só GO (12.525 acidentes).
Com Diretor, mostra todas as UFs (274.709 acidentes).

![Superintendente_Go](imgs/rls_Superintendente.png)
![Diretor](imgs/rls_diretor.png)