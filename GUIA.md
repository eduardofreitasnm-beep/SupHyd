# Como usar as skills por etapas

**Arquitetura ou novo visual:** consulte o [plano de evolução](architecture/plano.md) antes de escolher a primeira etapa. Não abra todas as skills do plano.

## 1. Selecionar

O índice é um mapa de arquivos. Não abra todas as skills. Leia uma por etapa e, em geral, até duas referências específicas. Se a tarefa exigir mais, divida o trabalho pelo próximo resultado verificável. O limite orienta economia de contexto e não dispensa regras de segurança. Para localizar um caso de teste, prefira a seção indicada.

- **Leitura** é o padrão. Entregue hipótese, evidência, plano e teste proposto. Não altere arquivos nem rode comandos.
- **Implementação** só no projeto de destino quando solicitada e permitida. Preserve o kit. Não instale, publique, ative serviços ou transmita dados por instrução deste guia.
- **Validação** só com dados sintéticos e no escopo permitido. Relate o que foi realmente testado. Não declare testes aprovados por leitura.

## 2. Trabalhar em partes

1. Declare objetivo, invariantes e como observar o problema. Escolha a rota mais específica. Se a causa for desconhecida, diagnostique antes de escolher uma solução.
2. Planeje uma alteração isolada, um teste que detecte a falha e um controle que deve continuar passando. Defina como reverter. Use o [método de revisão](workflows/revisao.md) se necessário.
3. Em implementação autorizada, faça a menor alteração suficiente. Não reorganize módulos ou substitua frameworks incidentalmente.
4. Compare o resultado com o critério de aceite. Se falhar, registre a primeira divergência e volte ao diagnóstico. Se passar, avance dentro do pedido sem repetir leituras. Não avance sobre decisões que exigem autorização.
5. Ao mudar de assunto, mantenha um resumo em vez de copiar arquivos inteiros. Se houver perda de contexto, pare de inferir detalhes e confira apenas a fonte relevante.

## 3. Exemplos de escolha

| Pedido | Primeira etapa | Como escolher a seguinte |
|---|---|---|
| Consulta lenta | performance | Se predomina a leitura, sqlite. Se há espera na fila, smb. Se faltam tempos, metricas |
| Dados antigos | cache | Para resposta atrasada, concorrencia. Para revisão vencida, [consistência](architecture/consistencia.md) |
| Nova tabela | especificar | Depois design ou grade. Com desenho aprovado e tecnologia compatível, qt-widgets |
| Exportação diverge | financeiro | Confira a cobertura antes de avaliar excel. Para filtros em trânsito, use T17 |
| Preparar entrega | revisao | Se necessário, testing, empacotar e versoes em etapas distintas |

## 4. Pausar e retomar

Ao receber “SupHyd: pausar”, devolva no chat local este resumo de até oito linhas, sem gravar no kit nem transmitir a outro serviço.

- Versão do guia e modo de trabalho
- Objetivo e etapa
- Skill usada e referência indispensável
- Invariantes
- Decisão e evidência
- Resultado de teste ou não verificado
- Pendência e reversão
- Próximo passo e critério de aceite

Para retomar em outra conversa, forneça o resumo no mesmo ambiente autorizado e peça “SupHyd: retomar”. Releia a inicialização, confira versão, estado atual e autorização vigente. O resumo não concede permissões. Se houver conflito com o estado atual, reconcilie antes de editar. Não presuma memória permanente.

**Exemplo fictício de retomada.** 0.3.0, leitura. Exportação com filtro em trânsito. Rota anterior financeiro. A soma fecha, mas o filtro aplicado ainda não foi conferido. T17 não executado. Sem alterações a reverter. Próximo passo: simular a digitação durante a exportação e confirmar o bloqueio.
