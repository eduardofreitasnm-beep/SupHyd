# SupHyd · 0.3.1

**Primeiro uso no VS Code**

1. Extraia o ZIP em uma pasta separada do aplicativo. Mantenha a estrutura de pastas. Não substitua o AGENTS.md do projeto.
2. Disponibilize a pasta extraída ao assistente do editor como referência local, conforme as permissões do ambiente. Se a IA não enxergar a pasta, anexe os arquivos de início, segurança e roteamento pelo próprio editor.
3. Cole no chat:

> Leia o arquivo LEIA-ME-IA.md do SupHyd local. Siga o primeiro contato em modo somente leitura e confirme a versão e os arquivos lidos.

Espere a confirmação de **0.3.1**, LEIA-ME-IA.md, SECURITY.md e AGENTS.md. Depois experimente **SupHyd: valores — simule o exemplo fictício de cobertura**. Confira a resposta no [catálogo de comandos](prompts/atalhos.md).

[Início para a IA](LEIA-ME-IA.md) · [Segurança](SECURITY.md) · [Rotas](AGENTS.md) · [Histórico](CHANGELOG.md)

Em outra conversa, repita a leitura inicial. Ao atualizar, extraia a nova cópia separadamente e aponte o assistente para uma única versão. O briefing CLAUDE.md é exclusivo da revisão visual.

Guia em português para projetar e revisar aplicativos desktop de alta densidade de informação. A primeira rodada usa uma tela fictícia de consulta diária. A entrega é documental. Não há instalação, execução automática, dependências ou integração com serviços.

**Para quem vai revisar o visual**, comece pelo [briefing do Claude](CLAUDE.md) e pelo [cenário sintético](prototypes/visao-diaria.md).

**Para quem vai aplicar o guia**, leia [segurança](SECURITY.md) e [instruções de trabalho](AGENTS.md). Abra apenas os documentos necessários para a tarefa. Se o assistente não carregar arquivos automaticamente, indique os caminhos na conversa.

| Objetivo | Leitura |
|---|---|
| Propor uma tela | [Direção visual](skills/design/SKILL.md) · [Tokens provisórios](design-system/tokens.json) |
| Especificar uma tabela | [Contrato de interação](components/tabela.md) |
| Avaliar uma tecnologia | [Arquitetura](architecture/desktop.md) |
| Diagnosticar espera | [Desempenho](skills/performance/SKILL.md) |
| Revisar uma entrega | [Validação](testing/aceite.md) · [Contribuição](CONTRIBUTING.md) |
| Trabalhar com pedidos curtos | [Prompts](prompts/atalhos.md) |

**Arquitetura ou novo visual:** consulte o [plano de evolução](architecture/plano.md) antes de escolher a primeira etapa. Não abra todas as skills do plano.

## 27 skills para leitura seletiva

[Índice de comandos](AGENTS.md) · [Guia de implementação e retomada](GUIA.md)

Guias originais em Markdown para uso manual. A versão do kit não comprova homologação no projeto de destino. A seleção depende da capacidade de leitura do assistente.

## Referências do kit

Comece pela [direção Livro](design-system/direcao.md), com tema claro inicial. Consulte [fundamentos](design-system/fundamentos.md), [movimento](design-system/movimento.md), [controles](components/controles.md) e [tabela agrupada](components/livro.md) conforme a tarefa.

- **Engenharia** — [Qt Widgets](architecture/qt-widgets.md) e [guia de implementação](skills/qt-widgets/SKILL.md).
- **Dados** — [consulta e revisão](architecture/consistencia.md) e [precisão e cobertura](architecture/valores.md).
- **Qualidade** — [método de revisão](workflows/revisao.md), [testes](skills/testing/SKILL.md) e [24 casos de aceite](testing/aceite.md).

Esta edição descreve comportamentos esperados. A validação no Windows continua pendente. Use somente dados inventados. Nenhum protótipo, instalador, hook ou plugin acompanha o guia.
