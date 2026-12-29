# Livro

Tabela em dois níveis em que a composição e o detalhe são a mesma superfície. Grupos com total no primeiro nível, itens sob demanda no segundo.

**Use** quando a pessoa precisa ver de que um total é feito e descer até a linha. **Não use** para lista plana (veja [tabela](tabela.md)), hierarquia com mais de dois níveis ou comparação entre dois itens.

## Anatomia

Cabeçalho 28 px, linhas 26 px, total fixo 30 px. Colunas: nome, números de apoio, valor, participação, barra com sinal, variação, resultado.

- **Grupo**: seta, nome em 600, contagem em `texto_apoio`, totais.
- **Item**: recuo de 32 px, peso 400, números de apoio em `texto_secundario`.
- **Sentinela**: última linha do grupo enquanto houver mais páginas. Diz “Mostrar mais, faltam 3.550”, “Carregando posições” ou o erro.
- **Total**: alinhado às colunas, sempre visível, soma tudo o que o filtro aplicado abrange e não só o carregado.

## Barra com sinal

Um eixo vertical por coluna, uma escala para todas as linhas. Positivo à direita, preenchido em `magnitude`. Negativo à esquerda, vazado. Grupo com 10 px de altura, item com 4 px. Item menor que 1 px não desenha. A participação é sobre a soma dos valores absolutos, e o cabeçalho precisa dizer isso.

## Comportamento

- Abre só com os totais. A primeira página dos grupos já abertos vem junto com os totais.
- A sentinela carrega sozinha quando chega pela borda de baixo ou recebe o foco. No meio da tela, espera clique ou Enter: carregar ali empurraria o que a pessoa está lendo.
- O foco que estava na sentinela passa para a primeira linha nova.
- Ordenar vale para os dois níveis, mantém abertos os grupos abertos e recomeça as páginas. Páginas pedidas na ordem antiga são canceladas.
- Filtrar refaz os totais. Atualizar mantém foco, grupos abertos e valores anteriores até a resposta.
- Se a revisão dos dados mudar entre páginas, recomeça do resumo e avisa. Nunca mistura.
- Grupo com parte dos itens sem resultado, quando autorizado, mostra a soma do que existe, marcada como parcial.
- Ausência de resultado ordena por último na ordem decrescente e aparece como “não informado”.

## Teclado

| Tecla | Efeito |
|---|---|
| ↑ ↓, Page Up, Page Down, Home, End | Move o foco, sem marcar |
| → / ← | Abre / fecha o grupo. Em um item, ← vai ao grupo |
| Enter | Alterna o grupo. Na sentinela, carrega ou tenta de novo |
| Espaço | Marca ou desmarca |
| Shift + setas | Estende a marcação |
| Ctrl + C | Copia as marcadas com cabeçalho |
| Esc | Desmarca tudo |

Marcação múltipla mostra contagem, soma e média na barra de estado.

## Cópia

Texto com tabulação e quebra `\r\n`, mais uma tabela HTML na mesma área de transferência. Hífen no lugar de −. Resultado ausente vira célula vazia. Só linhas carregadas entram: diferencie de exportar.

## Custo

O que pesa é a quantidade de linhas **carregadas**, não a existente: o relayout percorre todas. Pedir 50 por vez mantém o custo proporcional ao que a pessoa abriu. Para achar algo entre milhares, a saída é filtrar no provedor, não rolar.

## Aceite

- Com 30 mil itens, a abertura busca os totais e no máximo uma página por grupo aberto e visível.
- A soma das páginas é igual ao total do grupo, sem repetir nem pular, em todas as ordens.
- Nenhum número fica cortado nas larguras do documento de fundamentos.
- Tudo que o mouse faz, o teclado faz.
