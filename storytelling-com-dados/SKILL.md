---
name: "storytelling-com-dados"
description: "Use ao analisar dados ou gerar qualquer gráfico/dashboard: aplica os princípios de Storytelling with Data (contexto, gráfico certo, menos poluição, foco, narrativa)."
---

# Storytelling com dados

Baseada nas ideias de *Storytelling with Data* (Cole Nussbaumer Knaflic). Aplicar sempre que for analisar dados e mostrar o resultado em gráfico, tabela, dashboard ou slide. Se a skill `dataviz` estiver disponível, ela cuida de paleta e acessibilidade; esta cuida da mensagem.

## 1. Contexto antes do gráfico

Antes de plotar qualquer coisa, responder (pode ser só para si mesmo):

- **Quem** vai ver? (chefe, pessoal de obra, LinkedIn, eu mesmo)
- **O que** essa pessoa precisa saber ou fazer depois de ver?
- **Ideia central**: uma frase só, com um ponto de vista e o que está em jogo. Ex.: "O atraso da obra X vem de duas frentes de serviço, e se não houver reforço em janeiro o marco de março cai."

Se não der para escrever a ideia central, a análise ainda é exploratória. Nesse caso, falar isso e não fingir uma conclusão.

Diferenciar **exploratório** (achar o que é interessante, pode ter muitos gráficos) de **explicativo** (mostrar a conclusão, poucos gráficos e direcionados). O que vai para o usuário final é explicativo.

## 2. Escolher o visual certo

- **1 ou 2 números**: texto grande, sem gráfico ("72% das medições atrasaram").
- **Valores exatos para consulta**: tabela leve, com bordas mínimas; heatmap quando quiser destacar os padrões.
- **Tendência no tempo**: linha.
- **Comparar categorias**: barra horizontal (rótulos longos ficam legíveis), ordenada pelo valor e começando em zero.
- **Antes vs depois entre 2 pontos**: slopegraph.
- **Parte de um todo**: barra 100% empilhada ou barras simples. Evitar pizza e rosca.
- **Nunca**: 3D, eixo secundário (fazer dois gráficos ou rotular direto), barras que não começam em zero.

## 3. Tirar a poluição

Todo elemento precisa justificar a tinta que gasta. Por padrão, remover:

- borda do gráfico, fundo colorido, grid pesado (no máximo um grid cinza claro, ou nenhum);
- marcadores de ponto desnecessários e casas decimais demais;
- legenda separada: rotular as séries direto no fim da linha/barra;
- rótulos de eixo diagonais: virar o gráfico ou abreviar.

Usar os princípios de Gestalt: proximidade, semelhança e alinhamento organizam melhor do que caixas e linhas. Alinhar título e texto à esquerda.

## 4. Dirigir a atenção

- Começar com **tudo em cinza** e colorir só o que importa para a ideia central (uma cor de destaque, no máximo duas).
- Usar atributos pré-atentivos com intenção: cor, negrito, tamanho, posição. Se tudo está destacado, nada está.
- Cor com propósito e consistente: a mesma cor significa a mesma coisa no material todo. Não usar vermelho e verde como único contraste.

## 5. Pensar como designer

- Destacar o importante, eliminar distrações, criar hierarquia clara (título > dado destacado > resto).
- Texto acessível: títulos de eixo explícitos, unidades sempre visíveis, sem jargão quando o público não é técnico.
- Anotar direto no gráfico o que explica um pico ou uma queda.

## 6. Contar a história

- **Título = conclusão**, não descrição. "Custo por m² subiu 18% depois da troca de fornecedor", e não "Custo por m² por mês".
- Estrutura começo, meio e fim: situação → tensão (o problema/a mudança) → resolução (o que fazer).
- Terminar com a **ação recomendada** ou a pergunta que a pessoa precisa responder.
- Em sequência de gráficos/slides, cada um fala uma coisa; dá para ler só os títulos em ordem e entender a história.

## Checklist final (rodar antes de entregar)

1. Sei dizer a ideia central em uma frase?
2. O tipo de gráfico é o mais simples que mostra isso?
3. Tirei borda, grid, legenda e decimais que sobravam?
4. Só o que importa está colorido?
5. O título diz a conclusão?
6. Ficou claro o que a pessoa deve fazer?

Na resposta, entregar o gráfico com a conclusão em uma ou duas frases e não descrever cada ponto do gráfico.