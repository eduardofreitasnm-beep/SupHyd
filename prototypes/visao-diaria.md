# Visão Diária · cenário fictício

Especificação de teste em papel. Nenhum dado real. Use unidades genéricas e datas fictícias.

| ID | Grupo | Data | Valor |
|---|---|---|---:|
| A01 | Aurora | 10/04/2030 | 125,00 |
| A02 | Aurora | 10/04/2030 | -25,00 |
| A03 | Aurora | 10/04/2030 | 125,00 |
| B01 | Brisa | 10/04/2030 | 50,00 |
| A04 | Aurora | 11/04/2030 | 0,00 |

## Roteiro

- Selecione Aurora em 10/04. Mostre 3 itens e total de 225,00. Com duas linhas por página, valor decrescente e ID crescente, a primeira página contém A01 e A03. A segunda contém A02.
- Copie as duas primeiras linhas e exporte o resultado inteiro. As quantidades esperadas são 2 e 3. O total representa todas as páginas.
- Troque para 11/04. A04 tem valor zero. Brisa nessa data retorna zero linhas. Diferencie valor zero, ausência de registros e falha.
- Simule o retorno tardio de 10/04 depois do resultado de 11/04. O período aplicado continua em 11/04. Uma nova falha preserva a identificação do último resultado válido.
- Acrescente uma atualização fictícia ao mesmo dia entre páginas. Exija versão consistente ou reinício explícito da navegação, sem misturar versões.
