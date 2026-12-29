# Consistência da consulta

Uma resposta válida associa o contexto aplicado, a ordem, um identificador do pedido e a revisão dos dados. O identificador diferencia tentativas, inclusive quando o mesmo texto reaparece. A revisão identifica a versão lida. Data de referência e revisão têm funções distintas.

## Publicação e espera

- Guarde separadamente texto digitado, consulta pedida e resultado aplicado. O temporizador apenas adia a solicitação. Desabilite exportação imediatamente ao editar, durante a carga ou se houver divergência de origem, item, data, filtro ou ordem.
- Aplique resumo, totais e linhas iniciais juntos. Páginas, cópia, detalhes e série usam o contexto aplicado. Aceite resposta somente se o pedido ainda estiver ativo e corresponder à operação, seleção e revisão esperadas. Ao ordenar, invalide cursores e páginas pendentes.
- Cancelar restaura o último conjunto válido, se ainda permitido. Falha ou resposta antiga nunca autoriza exibir valores anteriores sob cabeçalho novo.
- Compare a resposta inicial com e sem a primeira página dos grupos visíveis. Limite o volume e meça até a tela utilizável. Não extrapole latência simulada.

## Revisão vencida

O provedor identifica a revisão. Prefira uma versão imutável identificada ou uma leitura consistente com escopo definido. Uma transação curta pode cobrir uma resposta, sem garantir a mesma visão para pedidos seguintes ou fontes independentes.

Identidade do arquivo, tamanho, horário, contador e sinais de diário são indícios de mudança. Igualdade desses sinais não comprova estabilidade. Compare data_version apenas na mesma conexão. Ao reconectar, descarte a referência e revalide os resultados dependentes.

Se não puder confirmar a revisão solicitada, interrompa a continuação, descarte páginas incompatíveis, sinalize a atualização e reinicie pelo resumo com tentativas limitadas. Se persistir, ofereça nova tentativa manual. Nunca finalize exportação misturando revisões. Revalide permissões antes de entregar resultados reutilizados.

Consulte [valores](valores.md) para distinguir ausência, parcial e zero.
