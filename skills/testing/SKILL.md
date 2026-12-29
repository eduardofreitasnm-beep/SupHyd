---
name: testing
description: Conferir interface desktop com tabela, carga em segundo plano e filtros. Use antes de entregar ou ao investigar defeito de tela.
---

> Uso local pelo SupHyd. Em modo de leitura, descreva as etapas sem executar testes ou alterar arquivos. Registre o que não pôde verificar.

# Testar

**Leia** `testing/aceite.md` e só os casos ligados ao que mudou.

1. Reproduza o defeito em um teste que falha. Só depois corrija.
2. Teste pelo que a pessoa faz: tecla, clique, texto. Não chame método interno para simular uso.
3. Dados fictícios com semente fixa. Inclua nulo, zero, negativo, nome longo e grupo vazio.
4. Toda tela com carga precisa destes cinco: resposta atrasada, resposta fora de ordem, cancelada, falha com nova tentativa, revisão mudada no meio.
5. Aja também **entre** estados: exporte, role e troque de item enquanto algo carrega. É onde o dado de um contexto entra em outro.
6. Olhe a tela em cada tema e na menor janela suportada. Teste verde não prova que está legível.
7. Rode três vezes. Falha intermitente é defeito, não azar.

**Relate:** o que rodou, em que sistema e versão, quantas vezes, e o que não foi conferido. Nunca escreva resultado que não obteve.
