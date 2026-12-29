---
name: sqlite
description: Otimizar consultas SQLite.
---

# Otimizar consultas SQLite

Use esta rota para a etapa indicada pelo pedido. Se faltar autorização para executar, entregue apenas diagnóstico e plano com exemplos fictícios.

## Diagnóstico

Separe espera, leitura e transformação antes de atribuir custo ao SQL. Compare planos de consulta em réplica sintética autorizada. Identifique varreduras, ordenações temporárias e funções aplicadas a colunas filtradas.

## Decisão

Compare filtro original e intervalo sobre valores normalizados apenas quando formatos, limites e nulos forem equivalentes. Não altere esquema ou índices da origem.

## Aceite

Use datas-limite, empates, nulos e distribuições desiguais. Exija os mesmos IDs, ordem e totais antes de comparar tempos frios e quentes.

Finalize com evidência, pendência e próxima ação. Identifique como não verificado o que não foi executado.
