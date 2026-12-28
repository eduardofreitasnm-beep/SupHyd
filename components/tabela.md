# Contrato de interação da tabela

| Ação | Comportamento esperado |
|---|---|
| Tab e Shift+Tab | Percorrer filtros, aplicar, tabela, paginação e exportar em ordem reversível |
| Setas e Shift+setas | Mover foco e estender seleção. Manter célula ativa visível |
| Ctrl+C | Copiar seleção com tabulações e quebras de linha, preservando sinal e casas decimais |
| Ordenar | Sinalizar direção no cabeçalho, desempatar por chave única e voltar à primeira página |
| Rolar | Fixar ID e cabeçalho. Não ocultar o foco atrás da coluna fixa |
| Exportar | Identificar filtros aplicados, versão e total de linhas. Distinguir de copiar seleção |
| Cancelar espera | Preservar os dados anteriores identificados e ignorar resposta tardia |

Mantenha separados os filtros editados e os aplicados. Durante a divergência, identifique o período exibido e suspenda a exportação até aplicar ou desfazer a edição. Se a versão deixar de estar disponível, peça uma atualização explícita. A data por si só não identifica uma revisão.

Teste ainda texto longo, sinal negativo, zero, valor ausente e cópia em planilha com configuração regional compatível.
