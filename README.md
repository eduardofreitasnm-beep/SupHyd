# SupHyd · 0.2.0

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

## Guia da versão 0.2.0

Comece pela [direção Livro](design-system/direcao.md), com tema claro inicial. Consulte [fundamentos](design-system/fundamentos.md), [movimento](design-system/movimento.md), [controles](components/controles.md) e [tabela agrupada](components/livro.md) conforme a tarefa.

- **Engenharia** — [Qt Widgets](architecture/qt-widgets.md) e [guia de implementação](skills/qt-widgets/SKILL.md).
- **Dados** — [consulta e revisão](architecture/consistencia.md) e [precisão e cobertura](architecture/valores.md).
- **Qualidade** — [método de revisão](workflows/revisao.md), [testes](skills/testing/SKILL.md) e [24 casos de aceite](testing/aceite.md).

Esta edição descreve comportamentos esperados. A validação no Windows continua pendente. Use somente dados inventados. Nenhum protótipo, instalador, hook ou plugin acompanha o guia.
