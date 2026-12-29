---
name: python
description: Separar responsabilidades em Python.
---

# Separar responsabilidades em Python

Use esta rota para a etapa indicada pelo pedido. Se faltar autorização para executar, entregue apenas diagnóstico e plano com exemplos fictícios.

## Diagnóstico

Trace uma ação da tela até a resposta. Marque dependências de widgets, acesso a dados e cálculo puro.

## Decisão

Escolha uma fronteira pequena. Descreva entrada, saída, erros e cancelamento. Injete um provedor fictício mantendo a assinatura pública.

## Aceite

Exercite o cálculo sem interface. Compare com a referência para vazio, zero e erro. Volte ao adaptador anterior se mudar o resultado.

Finalize com evidência, pendência e próxima ação. Identifique como não verificado o que não foi executado.

## Implementação incremental

1. Escolha uma ação, por exemplo trocar o filtro. Capture o comportamento de referência para sucesso, vazio, erro e cancelamento antes de editar.
2. Separe os parâmetros aplicados dos campos em edição. Mantenha na resposta o contexto, a revisão, linhas e totais associados. Preserve a serialização pública.
3. Extraia primeiro uma transformação pura, sem acesso a widgets, arquivos ou conexões. Injete o provedor de consultas em vez de importá-lo na tela. Não duplique regras de cálculo.
4. Mantenha aquisição e liberação de recursos sob responsabilidade explícita, inclusive em exceções. Trabalho demorado fica fora da thread visual. Aplique a resposta somente se a tentativa ainda for a atual.
5. Compare cada saída com a anterior, inclusive tipos, ordem, nulos e arredondamento. Volte ao adaptador anterior se houver diferença inexplicada. Não misture troca de framework com refatoração de cálculo.
