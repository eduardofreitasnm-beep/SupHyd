# Fundamentos

Valores em [tokens.json](tokens.json). Este texto diz como usá-los. Não copie hexadecimais para o código: leia o arquivo.

## Cores por função

| Função | Usar em | Não usar em |
|---|---|---|
| `fundo` / `superficie` / `realce` | Janela / tabela, painel, campo / cabeçalho, total, cursor | Mais de três níveis |
| `grupo` | Linha de grupo, um degrau acima do item | Fundo de painel |
| `bloco_espera` | Bloco no lugar do valor | Borda |
| `linha` / `contorno` | Divisória de linha / borda de controle, eixo | Caixa em volta de tudo |
| `texto` / `texto_secundario` / `texto_apoio` | Dado / dado de apoio / rótulo | `texto_apoio` sobre `selecao` |
| `acao_foco` | Foco, item escolhido, traço de série | Decoração, valor |
| `ganho` / `perda` | Resultado com sinal, divergência | Valor negativo comum |
| `aviso` | Dado atrasado ou incompleto | Erro |
| `magnitude` | Barra de tamanho | Categoria |
| `selecao` | Linha marcada | Cursor |

Texto tem no mínimo 4,5:1. Cor nunca é o único sinal: resultado leva + ou −, divergência leva ícone e palavra, negativo leva barra vazada do outro lado do eixo.

## Tipografia

Duas larguras da mesma família. A normal na interface, a condensada nos números, que ganha cerca de um dígito a cada dez sem reduzir o tamanho.

| Papel | px / peso | Uso |
|---|---|---|
| `total` | 23 / 500 | Um por tela |
| `destaque` | 18 / 600 | Valor no painel de detalhe |
| `titulo` | 16 / 600 | Página, nome no detalhe |
| `secao` | 13 / 600 | Subtítulo no painel |
| `indicador` | 15 / 500 | Apoios do total |
| `tabela`, `tabela_forte` | 14 / 400 e 600 | Item e grupo |
| `interface` | 13 / 400 e 500 | Controles e textos |
| `apoio` | 12 / 400 | Menor tamanho permitido |

IBM Plex tem licença OFL: embarque os arquivos e a licença com o aplicativo. Sem ela, a ordem de reserva está nos tokens. Teste a tela com a reserva, que é mais larga.

## Números (pt-BR)

Milhar com ponto, decimal com vírgula, casas fixas por coluna, alinhados à direita com o cabeçalho. Sinal − (U+2212) na tela e hífen na cópia, porque planilhas não leem o primeiro. `+` só em resultado. Arredondou para zero, perde o sinal. Número que não cabe vira `###`, nunca reticências: valor cortado engana.

## Estados

| Estado | Aparência |
|---|---|
| Cursor | `realce` |
| Pressionado | `acao.pressionado` no principal |
| Foco | Moldura de 2 px, sem mudar o fundo. É onde o teclado está |
| Marcada | Fundo `selecao` e um visto no recuo. É o que será somado e copiado. Coexiste com foco |
| Inativo | `texto_apoio`, sem cursor de mão |
| Abrindo outro item | Nomes ficam, valores viram blocos, totais viram travessão |
| Atualizando o mesmo item | Valores ficam a 80%, filete no topo, Cancelar no lugar de Atualizar |
| Sem dado na origem | “não informado” |
| Total parcial | O rótulo muda: “Resultado parcial, 8 de 11 produtos completos”, com destaque conforme [cobertura](../architecture/valores.md). No grupo, meio círculo ao lado do número. No total, a palavra “Parcial” |
| Vazio | Diz a causa: “Nenhuma posição com esse filtro” |
| Erro | O que falhou, se a tela mostra dado anterior, e Tentar de novo |

Um total nunca se apresenta como completo se faltar parcela. O percentual usa como base só o que tem resultado.

A diferença entre abrir e atualizar é a regra mais importante desta tabela. Ao abrir, o valor antigo pertence a outra coisa e precisa sumir.

## Medidas

Linha de 26 px por padrão, 32 px como opção. Controle de 28 px: é aplicação de mouse e teclado; em tela de toque, use 40. Cantos 3, 4 e 5 px, do controle ao flutuante. Espaços 4, 8, 12, 16, 26.

## Largura disponível

| Largura lógica | O que cede |
|---|---|
| ≥ 1440 | Nada. Detalhe ao lado |
| 1180 a 1439 | Detalhe fechado, abre por botão |
| 1000 a 1179 | Menu só com ícones e dica |
| 880 a 999 | Apoios do resumo saem; tabela rola na horizontal com a primeira coluna fixa |

Nunca cedem: total, data, atraso, nome da linha. Escolha manual da pessoa vence a regra automática. Calcule sempre em pixels lógicos: 1366 × 768 a 150% são 910 × 512.

## Ícones

Grade de 18, traço 1,5, pontas e cantos redondos, sem preenchimento, desenhados a 16 px. Um desenho por destino, sem repetir. SVG embutido, recolorido pelo tema. Botão só com ícone precisa de dica e nome acessível. Ícone não acompanha título nem número.

## Texto

O botão diz o que acontece: “Atualizar”, “Baixar carteira”. Frase curta, inicial maiúscula só na primeira palavra. Erro não pede desculpa e não culpa.
