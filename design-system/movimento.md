# Movimento

Movimento responde a uma ação ou avisa que algo continua. Nunca anuncia a chegada da tela.

| Momento | Duração | Curva | Observação |
|---|---|---|---|
| Cursor e pressão | 100 ms | saída suave | Só cor |
| Abrir lista, janela de comandos | 120 ms | saída suave | Opacidade e 4 px |
| Fechar | 0 a 80 ms | – | Mais rápido que abrir |
| Recolher menu | 180 ms | `0.2, 0, 0, 1` | Aceitável sem animação |
| Valor que mudou após atualizar | 900 ms | linear | Fundo dourado que some; só nos valores alterados |
| Consulta em andamento | contínuo | linear | Filete de 2 px, 30 quadros por segundo |
| Espera antes de avisar | 120 ms | – | Filete, Cancelar, blocos e esmaecimento só depois disso |
| Ordenar, filtrar, paginar, abrir grupo | 0 | – | Animar aqui atrasa a leitura |

**Limiares.** Até 120 ms, nenhum indicador: a tela piscaria. Se mudou o contexto, o valor antigo some já no primeiro instante. Depois de 120 ms, filete e Cancelar. Acima de 10 s, diga o que está sendo feito.

**Movimento reduzido.** Todas as durações vão a zero e o filete fica parado. O Qt não oferece um sinal único para a preferência do sistema: exponha uma opção no aplicativo.

**Sem placa gráfica.** Tudo acima é pintura simples e funciona por software. Não use desfoque, sombra grande animada nem opacidade em painel inteiro. Em acesso remoto, trate como movimento reduzido.

**Implementação em Widgets.** QSS não anima `:hover`: a troca é imediata e está bem assim. Não construa um animador por botão para ganhar 100 ms. O realce de valor usa uma única `QVariantAnimation` que repinta a tabela.
