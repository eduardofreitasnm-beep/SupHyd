# Fronteiras de uma aplicação desktop

A apresentação desenha os controles. O estado da tela guarda edição, filtros aplicados, seleção e identidade do pedido ativo. O cliente de consulta recebe uma solicitação tipada e devolve linhas, totais, período e revisão. A origem fictícia substitui qualquer integração durante o protótipo.

Ao receber uma resposta, confira se ela ainda corresponde ao pedido ativo. Troque linhas, totais e período juntos. Descarte respostas obsoletas. Diferencie cancelamento visual de interrupção confirmada do trabalho.

## Comparação proposta

Comece com uma única tabela em Qt Widgets. Compare uma variante com QML em um componente isolado somente se uma interação relevante justificar o custo. Mantenha constantes dados, ações, resolução e critérios de aceite. Registre abertura, memória, fluidez, teclado e comportamento sem aceleração gráfica. Se a variante não demonstrar vantagem, preserve a versão simples.

O exercício não exige servidor, conexão de rede, instalação ou alteração de um aplicativo existente. Para o perfil Windows com Python, siga o [plano de evolução](plano.md). A escolha para produção depende da homologação.
