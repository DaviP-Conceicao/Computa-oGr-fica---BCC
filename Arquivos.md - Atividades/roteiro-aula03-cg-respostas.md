# Renderização
## Roteiro de Atividades

- Nome: Davi Paulino
- Data: 15/08/2026



### Atividade 3.1.1: Hierarquia da representação vetorial

3.1.1
1.  A verce  é um ponto no espaço com 3 dimensões.s Em computação gráfica ela é meio que uma estrutura de dado
- com informações para renderizar, iluminar e texturizar cenas antes de rasterizar.

2. Uma aresta é um elemento de 1 unidade 1D que conecta 2 vertices em um espaço 3D, a sua relação definda unicamente com
- um par de referencias.

3. Uma face ou um poligno é a superficie de um plano 2D contruida por duas ou mais vértices. Isso permite que o objeto 3D relita luz e 
- receba texturas. A renderização em tempo real (como em jogos e simuladores), os modelos são convertidos em triângulos.

4. Uma mesh é um conjunto de dados com o objetivo de definir a superficie de um objeto tridimensional no espaço.
- A formação de uma mesh ocorre através de uma hierarquia de inclusão e conectividade, onde cada elemento constrói a camada seguinte

![alt text](modeling_meshes_structure_example.jpg)


Exemplo: Piramide de base Quadrada  de 5 vertices 

3.1.2

1. O que é visivel no warframe  e a sua geometria interna e traseira. Arestas, vertices e estruturas  que ficam do outro lado do objeto
 - Tambem é visivel a sua Topologia e fluxo da malha e  Erros de modelagem escondidos.

2. O Wireframe é util porque ele verifica se as arestas estão corretas e juntas para garantir a dobração de forma natural.
- Ela tambem otimiza o desempenho, detecta os bugs geométricos e tem a edição facilitada.

3.1.3
- A diferencia de vetorial e Matricial esta na matematica que fica independente de resolução. Esses dois podem descrever a estrutura dos objetos usando coordenadas x,y,z.  Representação Matricial / Raster (Imagem 2D): É discreta, finita e atrelada a uma resolução. Ela organiza a informação em uma grade/matriz bidimensional de pixels (linhas x colunas), onde cada ponto armazena apenas um valor numérico de cor (RGB). Se for ampliada demais, revela os pixels ("pixelização")
- Por que o resultado final na tela é sempre uma imagem raster?
- Por conta de uma limitação do hardware físico de exibição.

3.1.4 
## Promp: Antes de responder a minha proxima pergunta, voçe entende de computação grafica? me faça perguntas antes de eu te passar a minha pergunta. Agora responda a seguinte questão:  explique, com um exemplo, por que umamesma cena pode ser descrita tanto de forma vetorial (malha) quanto matricial (imagem renderi-zada), e o que se perde ao converter de uma representação para a outra.

Resposta da IA: 

- Sim, domino a área de Computação Gráfica — desde a matemática das transformações lineares e topologia de malhas até o funcionamento do pipeline de rasterização, shaders e ray tracing.Abaixo está a explicação com exemplo sobre as duas representações e as perdas na conversão.Exemplo Prático: Uma Xícara de Café sobre uma MesaRepresentação Vetorial (Malha 3D): É a descrição matemática e tridimensional da cena. Ela contém a lista de coordenadas $(x, y, z)$ dos vértices que moldam a xícara e a alça, as regras de como essas superfícies refletem a luz, a posição exata de uma lâmpada no espaço e as coordenadas da câmera virtual.Representação Matricial (Imagem Renderizada): É a "fotografia" 2D gerada ao olhar para essa cena de um determinado ângulo. O resultado é uma grade finita de pontos (ex: $1920 \times 1080$ pixels), onde a xícara passa a ser representada apenas por valores numéricos de cor (RGB) armazenados em cada célula dessa matriz.O que se perde ao converter da forma Vetorial para a Matricial?Ao passar pelo processo de renderização/rasterização, ocorrem quatro perdas fundamentais de informação:A Terceira Dimensão e Geometria Oculta (Profundidade):Na imagem matricial, os dados 3D são "achatados" em um plano 2D. Perde-se a capacidade de girar a câmera para ver o outro lado da xícara ou enxergar o que estava atrás dela. A geometria que ficou escondida é descartada.Independência de Resolução:A malha vetorial é contínua e pode ser aproximada infinitamente sem perder definição. A imagem matricial é finita: ao aplicar zoom, revela-se a grade de pixels (pixelização e serrilhados/aliasing).Individualidade e Editabilidade dos Objetos:Na malha vetorial, a xícara, a mesa e a lâmpada são entidades separadas. Na imagem matricial, tudo se transforma em uma única camada de pixels mesclados. Não é mais possível selecionar apenas a xícara sem usar ferramentas de edição de imagem.Capacidade de Recálculo Dinâmico (Luz e Animação):Todas as interações de iluminação, sombras, reflexos e físicas de animação são "queimadas" (baked) na matriz de pixels. Se você quiser mudar a cor da lâmpada ou mover a xícara, precisará recalcular e reprocessar toda a cena a partir do modelo vetorial original.

## Meu entendimento:
- que a representação Vetorial  é o metodo matematico  e tridimensional de uma cena com coordenadas e vértices que formam que tipo de
- objeto vc quer fazer a texturização, iluminação da cena. Mas ela acaba perdendo partes fundanmentais para gerar a informação.
