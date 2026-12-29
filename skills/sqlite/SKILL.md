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

## Investigação de carga fria

1. Use apenas massa sintética em ambiente permitido. Registre versão, volume, distribuição, parâmetros fictícios, linhas retornadas e tempo para consumir o resultado completo.
2. Compare EXPLAIN QUERY PLAN da referência e da variante. Registre acesso por índice, varreduras e ordenação temporária. Uma varredura isolada não prova lentidão. O plano não mede tempo.
3. Verifique se a consulta transforma a coluna de data linha a linha. Teste intervalo direto apenas com formato ordenável e semântica equivalente. Inclua limites, horas, datas inválidas e nulos. Confira os índices existentes antes de inferir que uma busca é possível.
4. Compare uma alteração por vez, incluindo redução de colunas ou agregação antecipada quando equivalente. Não modifique fontes oficiais, índices ou journal. Não proponha cópia de base para o cliente.
5. Repita com grupos grandes e pequenos. Registre tempos brutos, cache e custo de transformação separadamente. Uma melhoria sintética é hipótese para o destino. Se IDs, precisão, totais ou cobertura mudarem, descarte a variante e preserve a consulta anterior.
