---
name: desktop-design
description: Desenhar ou revisar a tela de um aplicativo desktop de dados densos. Use para modernizar uma tela, criar uma página, auditar consistência visual ou ajustar hierarquia, cor, estados e movimento.
---

> Uso local pelo SupHyd. Em modo de leitura, descreva as etapas sem executar testes ou alterar arquivos. Registre o que não pôde verificar.


# Desenhar e revisar telas

Não use para latência (`skills/performance/SKILL.md`) nem para escrever o código (`skills/qt-widgets/SKILL.md`).

**Leia sempre** `design-system/direcao.md` e `design-system/fundamentos.md`. **Leia se tocar no assunto** `components/livro.md` ou `components/tabela.md`, `components/controles.md`, `design-system/movimento.md`.

## Procedimento

1. Escreva a tarefa dominante em uma frase e a pergunta que a tela responde primeiro.
2. Liste o que existe hoje e não pode sumir: campos, ações, avisos, atalhos. Capturas são registro de função, não de aparência.
3. Conte o que aparece hoje sem rolar, na menor janela usada. Este é o número a superar.
4. Se for tela nova ou redesenho, esboce três arranjos que diferem na **estrutura**, não na cor. Escolha pela contagem do passo 3 e pelo passo 1. Diga por que os outros perderam.
5. Aplique tokens e componentes existentes. Precisa de algo novo? Proponha como mudança do sistema, não como exceção da tela.
6. Preencha os estados: abrindo, atualizando, vazio, erro, sem dado, atrasado, inativo.
7. Faça uma segunda passada só para retirar: rótulo óbvio, caixa, ícone, cor sem significado.
8. Confira o aceite e entregue.

## Obrigatório

- Total, item, origem e data visíveis durante a rolagem.
- Cor nunca sozinha. Texto ≥ 4,5:1 nos dois temas.
- Toda ação tem caminho por teclado.
- Trocar de item apaga os valores do anterior.
- Nada de número cortado.

## Entrega

Em revisão: tabela com problema, impacto, proposta e teste, por ordem de impacto, no máximo dez linhas. Em criação: arranjo escolhido, os descartados com motivo, estados, teclado, e o que ficou não verificado. Diferencie desenhado, simulado e testado.

## Aceite

Alguém responde à pergunta do passo 1 em até cinco segundos. A menor janela preserva ou melhora a densidade anterior. `testing/aceite.md` T04, T07, T08, T10 e T11.
