# Uma mudança por rodada

O guia funciona por leitura manual. Planejamento, implementação e revisão são etapas, sem necessidade de agentes adicionais.

1. **Delimitar.** Escreva o sintoma, uma hipótese falsificável e o comportamento que deve permanecer igual. Escolha um caso de aceite.
2. **Reproduzir.** Defina entradas sintéticas e o resultado esperado antes de propor a correção. Em ambiente de teste autorizado, registre a falha original. Sem execução, registre apenas a previsão.
3. **Isolar.** Compare uma variável por vez. Em falhas assíncronas, anote a sequência de pedidos, respostas, cancelamentos e revisões fictícias.
4. **Planejar.** Indique os poucos arquivos afetados, o critério de sucesso e como recuperar o comportamento anterior. Só implemente quando a tarefa no projeto de destino permitir.
5. **Verificar.** Repita o caso e um controle que já passava. Compare os mesmos dados, versão e ambiente. Refaça a medição se algum fator mudar.
6. **Revisar.** Procure regressão, exposição de dados e dependências novas. Informe limitações e o que permanece sem evidência.

## Exemplo de registro

T23 · Filtro A retorna depois de uma nova consulta A. Controle com duas respostas em ordem. Esperado: apenas o pedido atual altera a tela. Se falhar, revisar a identificação do pedido antes de alterar tempos de espera. Reversão: recuperar a versão anterior do tratamento de respostas. Estado inicial: não executado.
