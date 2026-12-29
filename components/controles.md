# Controles e peças

Altura de 28 px, canto 3 px, borda `contorno`. Todos têm cursor, foco e inativo definidos em [fundamentos](../design-system/fundamentos.md). Uma tela tem no máximo um botão principal.

| Peça | Finalidade e anatomia | Comportamento | Aceite |
|---|---|---|---|
| **Campo de contexto** | Rótulo em `texto_apoio` e valor em 500 dentro da mesma borda | Escolher aplica na hora. Na cascata, o dependente fica inativo | Rótulo visível sempre; setas trocam o valor |
| **Botão principal** | Fundo `acao.fundo` | Durante a consulta dá lugar a Cancelar, na mesma posição e largura | Texto ≥ 4,5:1 nos três estados |
| **Busca na tela** | Campo com botão de limpar | Aplica após 250 ms. Ctrl+F foca | Limpar volta ao resultado inteiro |
| **Faixa de resumo** | Um total e até três apoios. 62 px | Travessão ao abrir outro item | Total cabe com 14 dígitos |
| **Régua de datas** | Cinco dias úteis até a referência. Ponto cheio na posição, aberto na referência | `aviso` quando a distância passa do normal; frase diz quantos dias. Clicar em um dia com dados leva a ele; no teclado, o campo Data faz o mesmo | Compreensível sem cor |
| **Painel de detalhe** | 272 px. Nome (16), valor (18), resultado, série com datas nas pontas, pares, cinco maiores do grupo | Segue o foco da tabela, não a marcação | Trocar o foco rápido nunca mostra série de outra linha. O último ponto da série é o valor da tabela. “Maiores” some se a ordem não for por valor |
| **Ir para** | 540 px, campo e lista. Ctrl+K | Filtra páginas, itens, grupos e ações. Esc devolve o foco ao lugar de antes | Toda ação da tela está aqui |
| **Menu lateral** | 218 ou 50 px, agrupado por tarefa | Recolhe sozinho abaixo de 1180, salvo escolha manual | Recolhido tem dica e nome acessível |
| **Aviso de erro** | Faixa acima da tabela com Tentar de novo | Não abre janela. Não apaga dado válido | Diz se os valores são anteriores |
| **Barra de estado** | 28 px. Origem, mensagem, atalhos | Mensagem nova substitui a antiga; soma da marcação volta quando muda | Aviso não some por efeito colateral |

Custo: todas as peças são pintura simples. Nenhuma exige aceleração gráfica.
