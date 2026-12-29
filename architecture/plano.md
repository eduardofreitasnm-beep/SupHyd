# Plano de evolução desktop · Python, SQLite e Qt

Perfil de referência para aplicativos Windows com consulta por arquivos. Confirme localmente as condições do projeto. Se houver incompatibilidade, registre a divergência antes de propor uma migração. Por padrão, apenas diagnostique. Esta especificação não autoriza instalação, execução ou alteração.

## Tecnologias e limites

| Responsabilidade | Escolha para este perfil |
|---|---|
| Aplicação e processamento | Python. Manter a versão aprovada no projeto. Tipar contratos de entrada, resposta e erro. |
| Consulta e agregação | SQL no SQLite. Fontes oficiais somente leitura. Nenhuma alteração de índices, tabelas ou modo de diário na origem. |
| Novo visual | Python com PySide6 e Qt Widgets como primeira opção de protótipo, sujeita a aprovação e testes no destino. Modelo e visão separados. |
| Estilo | Tokens JSON locais para tema, tipografia e espaçamento. QSS local opcional para aparência. Não calcular valores em estilos ou delegates. |
| Movimento | Primeiro recursos de Qt Widgets. QML é opcional, restrito a componente com ganho demonstrado em comparação equivalente. |
| Transporte | Preservar contrato versionado existente em JSON por arquivos SMB. Sem servidor, HTTP, sockets adicionais, sincronização integral ou acesso direto do cliente às fontes. |
| Distribuição | Preservar executáveis separados e fluxo de empacotamento aprovado. Validar pacote e compatibilidade antes de substituir qualquer versão. |

Não introduza React, JavaScript, TypeScript, HTML, WebView ou um runtime web nesta trilha. Mantenha a interface atual durante a avaliação. Se Qt não estiver disponível ou autorizado, preserve o framework atual e avance só no desacoplamento e nas especificações.

## Ordem de ataque

Leia apenas a skill da etapa atual. Para localizar a próxima etapa, use o sintoma observado. A exploração visual com dados fictícios pode ocorrer em paralelo.

| Etapa | Skill inicial | Entrega que libera o avanço |
|---|---|---|
| 1. Estabilizar | [testing](../skills/testing/SKILL.md) | Identificar versão restaurável, falhas anteriores e testes bloqueados. Se não houver validação, sinalizar bloqueio de entrega. |
| 2. Mapear | [python](../skills/python/SKILL.md) | Rastrear uma ação da tela até a resposta. Distinguir lógica de domínio, estado, transporte e pintura. |
| 3. Medir | [performance](../skills/performance/SKILL.md) | Comparar caminho frio e quente com a mesma entrada, separar fila, consulta, transformação, envio e pintura. Sem medição, manter hipóteses. |
| 4. Corrigir uma causa | Rota abaixo | Registrar alteração mínima, comparação equivalente, regressões e reversão. |
| 5. Desacoplar | [refatorar](../skills/refatorar/SKILL.md) | Executar o caso sintético sem widgets e preservar o comportamento da tela existente. |
| 6. Prototipar | [design](../skills/design/SKILL.md) e depois [qt-widgets](../skills/qt-widgets/SKILL.md) | Uma tela densa com filtro, paginação, seleção, cópia, detalhe e estados de erro. Comparar com a referência. |
| 7. Homologar | [revisao](../skills/revisao/SKILL.md) | Verificar paridade, [aceite](../testing/aceite.md), permissões, execução offline e reversão. Usar empacotar e versoes em fases distintas. |

## Rota da etapa 4

- Leitura lenta mesmo sem fila → [sqlite](../skills/sqlite/SKILL.md). Se a consulta termina rápido e a transformação domina, siga python.
- Espera antes de iniciar ou muitas viagens → [smb](../skills/smb/SKILL.md). Compare resumo separado e com primeira página limitada. Não transfira tudo.
- Repetição de trabalho ou revisão divergente → [cache](../skills/cache/SKILL.md). Confira invalidação, autorização e custo do pré-aquecimento.
- Janela travada ou resposta atrasada → [concorrencia](../skills/concorrencia/SKILL.md). Se o gargalo já foi isolado na pintura, use grade.
- Crescimento após vários ciclos → memoria. Sem tempos por etapa → metricas. Divergência numérica → financeiro antes de otimizar.

## Primeira resposta esperada

Informe o fluxo confirmado, a parte inferida, o primeiro risco, a evidência faltante e uma única tarefa com aceite e reversão. Não afirme conhecer o código sem leitura autorizada. Não faça reescrita integral.
