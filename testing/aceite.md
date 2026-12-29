# Roteiro de aceite

Comece com todos os casos como **não verificados**. Para cada execução registre ambiente fictício, versão, esperado, observado e resultado. Uma revisão em papel só valida a especificação.

| Caso | Critério |
|---|---|
| T01 · totais | Aurora em 10/04 tem 3 IDs distintos e total 225,00 em ambas as páginas |
| T02 · teclado | Usar filtro, tabela, cópia e paginação sem mouse ou perda de foco |
| T03 · exportação | Copiar 2 linhas e exportar 3 da mesma revisão |
| T04 · estados | Distinguir zero, vazio, falha e dado anterior por texto |
| T05 · concorrência | Resposta antiga não substitui o pedido mais recente |
| T06 · revisão | Mudança entre páginas mantém a versão ou reinicia a navegação explicitamente |
| T07 · escala | Informar pixels lógicos, linhas inteiras visíveis e rolagem horizontal em 1366 × 768 e 1920 × 1080 a 100%, 125% e 150%, descontando barra de tarefas e título |
| T08 · acessibilidade | Conferir contraste e foco nos dois temas, sem depender só de cor ou movimento |
| T09 · recuperação | Após falha ou cancelamento, tentar novamente sem duplicar resultados |
| T10 · densidade | Linhas visíveis sem rolar ≥ versão anterior na mesma janela |
| T11 · leitura | Número que não cabe aparece como `###`. Nenhum valor truncado com reticências |
| T12 · troca de contexto | Ao mudar origem ou item, nenhum valor anterior permanece. Cancelar restaura campos e dados juntos |
| T13 · páginas | Soma e contagem das páginas iguais ao total, em toda ordem, com valores ausentes e empates |
| T14 · volume | Com 30 mil itens: abertura sem buscar todos; repintura < 16 ms; inserir página com 5 mil carregadas < 50 ms |
| T15 · tema | Alternar mantém foco, marcação, grupos abertos e rolagem, em menos de 150 ms |
| T16 · parcial | Com um grupo sem resultado e outro pela metade, rótulo, grupo, total, detalhe e exportação dizem que é parcial. Percentual ignora quem não informou |
| T17 · filtro em trânsito | Entre digitar e aplicar: exportação inativa, página nova usa o filtro aplicado, desfazer não consulta, cancelar devolve o texto |
| T18 · série | Mesma consulta e revisão da tabela; último ponto igual ao valor da linha |
| T19 · salto | Ir ao último grupo com outro aberto acima: a linha em foco continua visível depois das cargas |
| T20 · espera curta | Resposta em menos de 120 ms não mostra filete, Cancelar nem blocos |
| T21 · reconciliação | As três somas de `architecture/valores.md` |
| T22 · cobertura | Exemplo de valores: 2 grupos completos, 1 parcial, 1 ausente. Subtotal 170 só quando permitido. Sem autorização, ocultar também na exportação |
| T23 · retorno A → B → A | Entregar a primeira resposta A por último. Só a segunda A pode atualizar a tela. Ordenar invalida páginas anteriores |
| T24 · revisão expirada | Interromper a exportação entre páginas. Não disponibilizar arquivo misto. Limitar tentativas e informar a pessoa |

Os tempos T14 e T15 são metas experimentais sujeitas a medição no equipamento de destino.

Para cada falha, indique uma correção isolada, como testá-la e como retomar a versão anterior. Não publique capturas ou registros de ambientes reais.
