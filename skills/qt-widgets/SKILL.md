---
name: qt-widgets
description: Implementar em PySide6 e Qt Widgets uma tela já desenhada, ou corrigir pintura, teclado, seleção, carregamento sob demanda e troca de tema.
---

> Uso local pelo SupHyd. Em modo de leitura, descreva as etapas sem executar testes ou alterar arquivos. Registre o que não pôde verificar.


# Implementar em Qt Widgets

Exige desenho definido. Sem ele, comece por `skills/design/SKILL.md`.

**Leia sempre** `architecture/qt-widgets.md`. **Leia o componente** que vai implementar.

## Procedimento

1. Declare o que não muda: contrato de dados, regras, atalhos, textos.
2. Escreva ou reutilize o contrato tipado. Faça um provedor fictício com volume realista antes da tela.
3. Modelo com teste próprio, sem janela: contagens, páginas, ordem, ausência.
4. Pintura em um delegate. Cores e fontes vêm só do módulo de tema.
5. Entrada: teclado primeiro, mouse depois.
6. Consultas fora da thread da interface, com cancelamento, descarte de resposta tardia e revisão.
7. Meça na máquina de destino: abertura, memória, uma repintura, página inserida com muitas linhas carregadas, troca de tema.
8. Olhe capturas nas larguras de `fundamentos.md`, nos dois temas e a 150%.

## Obrigatório

- Nenhum hexadecimal, tamanho ou fonte fora do módulo de tema.
- Nenhuma consulta, leitura de disco ou espera na thread da interface.
- Falha de rede ou banco vira mensagem com nova tentativa, nunca janela travada.
- `setAccessibleName` em controle sem texto visível.

## Evite

Um widget por linha. `resizeColumnToContents` com muitas linhas. Folha de estilo por widget. Animar geometria. QML para o que o delegate resolve.

## Aceite

Testes rodam sem abrir janela. Meça a repintura no destino e compare com T14. `testing/aceite.md` T01 a T24 com resultado, ou “não verificado”.
