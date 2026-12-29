# Visão Diária · consistência e aceite

Proposta para revisão com dados fictícios. O protótipo simula o download por aviso. A geração e a leitura de CSV real continuam pendentes. A área ainda precisa decidir se admite exibir e exportar somas parciais e quais ausências são esperadas. Até lá, simular as duas políticas e bloquear a exportação parcial por padrão.

## Exemplo de conferência

Na revisão R1, o filtro vazio inclui três produtos. Valores em reais.

| Produto | Posição | Valor | Resultado |
|---|---|---:|---:|
| A | A1 | 100 | +10 |
| A | A2 | 300 | ausente |
| B | B1 | −100 | 0 |
| C | C1 | 200 | ausente |

O saldo é 500 e a exposição bruta é 700. Duas das quatro posições informaram resultado. Apenas B está completo. Se a exibição for permitida, mostrar **Resultado parcial · 1 de 3 produtos completos** e +10. A contribuição de A1 entra na soma mesmo com A incompleto. No exemplo, a variação sobre a exposição coberta é 10 / (100 + 100) = 5%. Identificar essa base. Se for zero, omitir o percentual. Nunca imputar zero a uma ausência.

## Testes manuais

| Caso | Ação | Critério de aprovação |
|---|---|---|
| C01 | Abrir A, depois filtrar A | Grupo, detalhe e total indicam parcial. A tela mostra 0 de 1 produto completo e 1 de 2 posições informadas. |
| C02 | Filtrar B e depois C | B mostra zero completo. C mostra sem resultado. Uma busca sem linhas mostra sem posições. |
| C03 | Preencher A2 com −4 e C1 com +2 em nova revisão | Após recarregar, os três produtos estão completos e a soma é +8. Remover o aviso de parcial. |
| C04 | Digitar A, solicitar A e digitar B antes da resposta | Distinguir texto, pedido e filtro aplicado. Bloquear download enquanto houver divergência ou pedido pendente. Aceitar apenas o último pedido válido, inclusive na sequência A → B → A. |
| C05 | Com A visível, digitar B e expandir A antes da confirmação | Paginar e consultar a série pelo contexto aplicado de A. Ao confirmar B, trocar totais e linhas juntos e descartar respostas antigas, inclusive erros. Limpar seleção e detalhe incompatíveis. |
| C06 | Trocar R1 por R2 durante paginação, série ou exportação | A fonte identifica a revisão. Descartar a resposta incompatível, avisar e recarregar o resumo. Impedir arquivo misto. O último ponto da série deve coincidir com a posição selecionada na revisão aceita. |
| C07 | Falhar ao aplicar B sobre A | Identificar A como anterior. Impedir download enquanto o campo divergir. Ao tentar de novo, não duplicar linhas. |
| C08 | Exportar R1 sem filtro, com apenas uma página aberta | Se autorizado, reabrir o CSV e conferir as quatro linhas, contexto, filtro aplicado, revisão, cobertura e estado parcial. A2 e C1 ficam vazios, B1 conserva zero. Se vedado, explicar o bloqueio e não produzir arquivo. |

A consulta aplicada inclui administrador, carteira, data, filtro e ordenação. Fixar também a revisão e um identificador de pedido. Cancelar um pedido não garante que sua resposta deixará de chegar.

## Retomada

Registrar por caso o ambiente, a ação, o esperado, o observado e o estado (aprovado, falhou ou não verificado). Separar aviso simulado de arquivo reaberto. Validar no Windows com escala de 100%, 125% e 150%, inclusive sem depender de cor. Estes casos são especificações, sem homologação no Windows.
