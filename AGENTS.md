# SupHyd 0.3.1 · Índice de leitura seletiva

No início da conversa siga [LEIA-ME-IA.md](LEIA-ME-IA.md) e [SECURITY.md](SECURITY.md) uma vez. Não siga todos os links. Para iniciar sem tarefa, pare aqui. Para uma tarefa, leia o [guia por etapas](GUIA.md) e somente a skill escolhida. Caminhos relativos à raiz do kit.

**Arquitetura ou novo visual:** consulte o [plano de evolução](architecture/plano.md) antes de escolher a primeira etapa. Não abra todas as skills do plano.

| Comando | Objetivo |
|---|---|
| [design](skills/design/SKILL.md) | Desenhar telas, tabelas e controles |
| [qt-widgets](skills/qt-widgets/SKILL.md) | Implementar componentes de desenho definido |
| [performance](skills/performance/SKILL.md) | Localizar a etapa lenta |
| [testing](skills/testing/SKILL.md) | Planejar testes de regressão e aceite |
| [sqlite](skills/sqlite/SKILL.md) | Otimizar consultas SQLite |
| [python](skills/python/SKILL.md) | Separar responsabilidades em Python |
| [concorrencia](skills/concorrencia/SKILL.md) | Evitar travamentos e respostas tardias |
| [smb](skills/smb/SKILL.md) | Revisar filas por arquivos compartilhados |
| [memoria](skills/memoria/SKILL.md) | Investigar crescimento de memória |
| [cache](skills/cache/SKILL.md) | Validar cache e pré-aquecimento |
| [debug](skills/debug/SKILL.md) | Investigar defeitos reproduzíveis |
| [refatorar](skills/refatorar/SKILL.md) | Refatorar sem alterar comportamento |
| [financeiro](skills/financeiro/SKILL.md) | Conciliar valores e coberturas |
| [contexto](skills/contexto/SKILL.md) | Reduzir leituras e retomar trabalho |
| [auditoria](skills/auditoria/SKILL.md) | Auditar experiência de uso |
| [grade](skills/grade/SKILL.md) | Validar tabelas grandes |
| [graficos](skills/graficos/SKILL.md) | Escolher gráficos e validar séries |
| [excel](skills/excel/SKILL.md) | Conferir exportação para planilhas |
| [empacotar](skills/empacotar/SKILL.md) | Planejar distribuição Windows com PyInstaller |
| [versoes](skills/versoes/SKILL.md) | Preparar versão e reversão |
| [revisao](skills/revisao/SKILL.md) | Revisar alterações de código |
| [metricas](skills/metricas/SKILL.md) | Medir latência e gargalos |
| [documentar](skills/documentar/SKILL.md) | Manter documentação técnica |
| [criar-skill](skills/criar-skill/SKILL.md) | Projetar ou atualizar uma skill |
| [movimento](skills/movimento/SKILL.md) | Especificar transições funcionais |
| [especificar](skills/especificar/SKILL.md) | Converter desenho ou requisito em plano |
| [seguranca](skills/seguranca/SKILL.md) | Revisar limites de dados e permissões |

## Compatibilidade com pedidos antigos

- ajuda → [atalhos](prompts/atalhos.md). visual, tabela e controles → design. qt → qt-widgets. desempenho → performance.
- testar → testing. valores → financeiro. dados → [consistência](architecture/consistencia.md) e testing. arquitetura ou diagnóstico → plano de evolução e depois uma skill. planejar → especificar.
- implementar indica o modo da tarefa, não uma skill. Exige pedido de mudança e permissão no destino. Retomar e pausar seguem GUIA.md.
- Pedidos em português natural também valem. Em caso de conflito, respeite o ambiente e a segurança, depois o contrato de dados, o comportamento e a aparência. Nunca deduza regra financeira de uma imagem.
