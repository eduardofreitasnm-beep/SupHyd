# Contrato de interação da tabela

Vale para toda tabela. A variante com grupos está em [livro](livro.md).

| Ação | Comportamento esperado |
|---|---|
| Tab e Shift+Tab | Percorrer contexto, ações, filtro, tabela em ordem reversível. A tabela é uma parada só |
| Setas | Mover o foco sem marcar. Shift estende, Espaço marca |
| Ctrl+C | Copiar as linhas marcadas com cabeçalho, tabulação e hífen no negativo |
| Ordenar | Seta e texto no cabeçalho, desempate por chave única, recomeço da primeira página |
| Rolar | Cabeçalho, total e primeira coluna fixos. O foco nunca fica atrás deles |
| Redimensionar | Arrastar a borda; duplo clique ajusta ao conteúdo. Depois disso, a largura é da pessoa |
| Exportar | Nomear origem, item, data, revisão, filtro e total de linhas. Inativo enquanto o período está mudando |
| Cancelar espera | Voltar os campos e os dados ao último resultado válido. Ignorar resposta tardia |

**Contexto em cascata.** Se um campo define as opções do outro (a base define os itens e as datas), ele vem primeiro, o seguinte fica inativo durante a troca, e o valor anterior some. Ao voltar, a tela lembra a última escolha daquela base.

**Digitado, pedido e aplicado são três filtros.** O digitado vive no campo. O pedido vive na consulta em andamento. O aplicado vive **dentro do resultado** que está na tela. Páginas, detalhe, cópia e exportação usam só o aplicado. Aplicar sozinho após 250 ms é bom para quem digita, mas não elimina a diferença: enquanto digitado e aplicado divergem, a exportação fica inativa. Voltar ao texto aplicado cancela a espera. Cancelar devolve o texto aplicado ao campo.

**Carregamento.** Página por cursor (última chave lida), não por deslocamento. Toda página carrega a consulta e a revisão do resumo. Veja [consistência](../architecture/consistencia.md).

Teste texto longo, negativo, zero, ausente e cópia em planilha com configuração regional compatível.
