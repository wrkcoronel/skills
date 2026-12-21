---
name: "design-de-graficos"
description: "Use ao criar, revisar ou criticar qualquer gráfico: aplica os princípios de design de figuras do livro Fundamentals of Data Visualization (Claus Wilke)."
---

# Design de gráficos (base: Claus Wilke, *Fundamentals of Data Visualization*)

Referência: https://clauswilke.com/dataviz (livro gratuito, licença CC BY-NC-ND 4.0). Esta skill resume os princípios com palavras próprias; para detalhes, consultar o capítulo citado.

Complementa a skill `storytelling-com-dados`: aquela cuida da **mensagem** (o que o leitor deve concluir); esta cuida da **codificação visual** (se o gráfico é correto, legível e honesto). Ao revisar um gráfico, aplicar as duas.

## Como usar

1. Ao **criar** um gráfico: escolher o tipo pela tabela da seção 2, depois passar pelo checklist da seção 4 antes de entregar.
2. Ao **revisar/criticar**: classificar cada problema como **errado**, **ruim** ou **feio** (seção 1), começando pelos errados. Para cada problema, dizer o princípio violado e a correção concreta.

## 1. Classificação dos problemas (cap. 1)

- **Errado**: matematicamente incorreto ou enganoso (barra sem começar no zero, escalas diferentes que parecem iguais, área desproporcional ao valor). Sempre corrigir.
- **Ruim**: correto, mas difícil de ler ou que induz a leitura errada (cores demais, rótulos sobrepostos, tipo de gráfico inadequado, leitor precisa decodificar legenda).
- **Feio**: problema estético que não atrapalha a leitura (cores saturadas, desalinhamento). Corrigir por último.

## 2. Escolher o tipo de gráfico (caps. 5 a 16)

| Pergunta | Opções preferidas |
|---|---|
| Quantidades por categoria | barras (começando no zero), pontos (quando o zero não é relevante), heatmap para duas categorias |
| Distribuição de uma variável | histograma, densidade; ECDF/q-q para comparar com teórica |
| Muitas distribuições | boxplot, violino, strip/sina plot, ridgeline |
| Proporções | barras empilhadas ou lado a lado; pizza só com poucas partes e para mostrar fração simples |
| Relação entre variáveis numéricas | dispersão; bolhas para 3ª variável; matriz de correlação para muitas |
| Série temporal | linha (pontos ligados), com eixo x no tempo |
| Tendência | linha suavizada ou ajuste, mostrando os dados brutos por baixo |
| Incerteza | barras de erro, faixas de confiança, distribuições; deixar claro o que a faixa representa |

Com **poucos pontos** (ex.: 3–5 valores), considerar uma tabela ou pontos rotulados antes de montar algo elaborado.

## 3. Princípios de design (caps. 2–4 e 17–26)

**Estéticas e escalas (cap. 2–3)**
- Todo gráfico mapeia dados em estéticas (posição, cor, tamanho, forma). Posição é a mais precisa: usar para o dado mais importante.
- Mesma unidade nos dois eixos → mesma proporção de aspecto.
- Escala log quando os dados variam em ordens de grandeza ou quando o que importa são razões/multiplicações. Rotular os ticks em valores reais, não em log.

**Tinta proporcional (cap. 17)**
- A área ou o comprimento desenhado deve ser proporcional ao valor.
- Barras e áreas em escala linear começam no zero. Se o zero não faz sentido, usar pontos em vez de barras.
- Mostrar diferença em relação a uma referência é válido, desde que explícito (valores negativos vão para o outro lado).
- Em escala log, barras representam razões e partem de 1; para quantidades em log, usar pontos.

**Pontos sobrepostos (cap. 18)**
- Transparência, jitter, ou 2D bins/contornos quando há muitos pontos.

**Cor (caps. 4 e 19)**
- Três usos: distinguir grupos (qualitativa), representar valores (sequencial ou divergente), destacar. Usar só com propósito.
- Qualitativa: ideal 3–5 categorias, no máximo ~8; acima disso, rotular direto ou agrupar.
- Sequencial: luminosidade variando de forma monotônica. Divergente: ponto neutro no meio com significado (zero, mediana).
- Nunca arco-íris para dado contínuo.
- Evitar áreas grandes muito saturadas.
- Pensar em daltonismo (~8% dos homens): usar paleta Okabe–Ito para categorias, evitar vermelho×verde, testar com simulador. Cor é mais difícil de distinguir em pontos pequenos e linhas finas.

**Codificação redundante (cap. 20)**
- Não depender só de cor: combinar com forma, posição ou rótulo direto.
- Preferir rótulo direto nos dados a uma legenda separada; se houver legenda, mesma ordem visual dos dados.

**Figuras com vários painéis (cap. 21)**
- Small multiples: mesmo tipo de gráfico, um painel por grupo, ordem lógica (ranking, tempo).
- **Mesmas escalas em todos os painéis**: o leitor assume que são iguais. Se precisarem ser diferentes, deixar isso visualmente óbvio e avisar na legenda/nota.
- Mesmas cores, símbolos e ordem para as mesmas categorias em todos os painéis; elementos alinhados.
- Figuras compostas: rótulos a, b, c pequenos, da esquerda para a direita, de cima para baixo.

**Títulos, legendas e tabelas (cap. 22)**
- Todo gráfico precisa de título, e o título diz **o ponto** da figura, não o que ela contém.
- Em relatório/documento, o título faz parte da legenda abaixo da figura; título dentro do gráfico só em peça avulsa (post, infográfico).
- Eixos numéricos com nome da variável e unidade; omitir título só quando o rótulo é autoexplicativo (anos, sexo).
- Tabelas: sem linhas verticais nem linhas entre as linhas de dados; texto alinhado à esquerda, números à direita; mesmo número de casas decimais por coluna; legenda da tabela acima dela.

**Equilíbrio, legibilidade e forma (caps. 23–26)**
- Equilibrar dados e contexto: nem poluído (grade pesada, enfeite) nem tão limpo que os dados fiquem flutuando sem referência. Grade fina e clara quando ajuda a ler valores.
- Rótulos de eixo e textos grandes o bastante para ler na escala final (o erro comum é ficar pequeno demais).
- Preferir formas preenchidas e sombreadas a só contornos/linhas finas.
- Não usar 3D em gráfico 2D (distorce a leitura); 3D real só quando interativo ou estritamente necessário.

**Arquivos (cap. 27)**
- Vetorial (SVG/PDF) para gráficos de linhas e texto; PNG para raster; JPEG só para fotos.

## 4. Checklist antes de entregar

- [ ] O tipo de gráfico combina com a pergunta e com a quantidade de dados?
- [ ] Barras/áreas começam no zero (ou é usada outra marca)?
- [ ] Painéis/linhas lado a lado usam a mesma escala — ou a diferença é explícita?
- [ ] Faixas muito desiguais: considerada escala log ou valor relativo (ex.: % da mediana)?
- [ ] Quando "maior" nem sempre é melhor, o sentido está indicado ou normalizado?
- [ ] Cor tem propósito, poucas categorias, paleta segura para daltonismo, informação não depende só da cor?
- [ ] Rótulos diretos, sem sobreposição, casas decimais consistentes, tamanho legível?
- [ ] Eixos com variável e unidade?
- [ ] Título diz o ponto da figura?
- [ ] Sem 3D, sem enfeite, grade leve?