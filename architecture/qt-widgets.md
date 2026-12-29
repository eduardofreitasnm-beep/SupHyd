# Implementar em Qt Widgets

Orientações específicas de PySide6 6.x. A camada conceitual está em `design-system/` e `components/` e não depende delas.

## Camadas

`contrato` (tipos e protocolo do cliente) ← `modelo` (QAbstractItemModel) ← `tabela` e `peças` (pintura e entrada) ← `janela` (orquestra). O provedor implementa o contrato e nunca importa Qt. Trocar o provedor não toca em tela.

O contrato separa cinco chamadas: origens (configuração), catálogo da origem, resumo, página e detalhe. Todas, menos a primeira, recebem uma função `cancelado()`.

## Regras que custaram erro

1. **Resposta tardia tem duas portas.** Cancele a tarefa e confira de novo na thread da interface: a resposta pode já estar na fila de eventos.
2. **Reordenar cancela páginas pendentes.** Senão chega uma página na ordem antiga.
3. **Relayout chama `flags`, `index` e `rowCount` milhares de vezes.** Combine as constantes de `Qt.ItemFlag` uma única vez no módulo e responda com comparação de inteiros. Devolva `ItemNeverHasChildren` nos itens. `setUniformRowHeights(True)` é obrigatório.
4. **Coluna fixa é uma segunda QTreeView por cima.** Dá-lhe modelo só enquanto houver rolagem horizontal; escondida com modelo, dobra o custo de tudo.
5. **Chame `executeDelayedItemsLayout()` antes de perguntar o que está visível.** Depois de inserir linhas, as posições ainda são as antigas.
6. **O estilo Fusion tinge a linha em foco.** `setAllColumnsShowFocus(False)` e desenhe o foco em `drawRow`.
7. **Seta marca a linha por padrão.** Para separar foco e marcação, devolva `NoUpdate` em `selectionCommand` quando não houver Shift.
8. Verifique se o método de espera do teste altera a latência observada.
9. **Folha de estilo na janela, não no aplicativo**, e uma só, gerada dos tokens.
10. Meça o efeito das tarefas em segundo plano sobre a pintura.

11. Teste a restauração de datas após cancelar uma troca de contexto.
12. **Página não lê o campo da tela.** Ela lê a consulta guardada no resultado. Do contrário, linhas do filtro novo entram nos totais antigos.

## Fontes, ícones e escala

`QFontDatabase.addApplicationFont` com arquivos embarcados, `setPixelSize`, `setFeature(QFont.Tag("tnum"), 1)` (Qt 6.7 ou mais novo). SVG recolorido em 1× e 2×. O Qt 6 já trata escala; nunca multiplique medidas por conta própria.

## Dependência

Avalie PySide6-Essentials para o protótipo. Verifique módulos, licença e empacotamento antes de adotar uma dependência.

## QML

Não foi necessário. Reabra a discussão se surgir gráfico interativo com milhares de pontos ou gesto contínuo, sempre em componente isolado e com a comparação descrita em [desktop](desktop.md).
