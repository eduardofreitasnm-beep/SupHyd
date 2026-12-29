---
name: desktop-performance-review
description: Planejar medições reproduzíveis de latência e consistência com entradas fictícias.
---

> Uso local pelo SupHyd. Em modo de leitura, descreva as etapas sem executar testes ou alterar arquivos. Registre o que não pôde verificar.


# Diagnóstico de espera

Use ao comparar duas estratégias de processamento. Não atribua ganho de desempenho a uma alteração estética.

1. Fixe versão, volume sintético, filtros, ordem, número de solicitações e estado inicial do cache.
2. Separe espera, consulta, transformação, serialização, entrega e renderização. Meça também o tempo percebido até a tela estar utilizável. Evite somar etapas paralelas.
3. Compare carga fria, repetida, pré-aquecida e simultânea. Informe número de repetições, mediana e dispersão. Se a amostra for pequena, mostre os valores observados.
4. Antes de comparar velocidade, confira IDs, duplicidades, totais, datas-limite, paginação e exportação. Simule mudança da fonte e cancelamento.
5. Relate hipótese, evidência, limitação e decisão. Sem execução, entregue apenas o plano.

Rejeite a variante se houver diferença inexplicada nos resultados. Preserve a referência anterior para nova comparação.
