# Projeções, volume de visualização e pipeline de visualização (Parte 1)
## Roteiro de Atividades

- **Nome:** Davi Paulino Conceição
- **Data:** 20/10/2026

---

### Atividade 1: Setup e comparação lado a lado (ortográfica × perspectiva)

#### Previsão e Observação (Passo 5)
* **Tamanho aparente dos cubos distantes:** Na metade esquerda (perspectiva), o tamanho aparente dos cubos diminui progressivamente à medida que se afastam ao longo do eixo $-Z$ (fenômeno de escorço/foreshortening). Na metade direita (ortográfica), todos os cubos mantêm exatamente as mesmas dimensões na tela, independentemente da distância.
* **Paralelismo das arestas do corredor:** Na perspectiva, as arestas do chão e do corredor que são paralelas ao eixo $Z$ convergem visualmente em direção a um ponto de fuga. Na projeção ortográfica, essas arestas permanecem estritamente paralelas na imagem

#### Reflexão e Prática
1. **Largura do cubo mais próximo e propriedade da projeção ortográfica:**  
   Ao afastar as câmeras para $Z = 30$, na projeção perspectiva a largura do cubo mais próximo reduziu de aproximadamente **120 pixels** para **40 pixels**. Na projeção ortográfica, a largura do cubo permaneceu exatamente em **80 pixels** antes e depois do deslocamento.  
   * **Propriedade evidenciada:** Evidencia que na projeção ortográfica as linhas de projeção são paralelas e a coordenada de profundidade $Z$ não afeta a escala projetada no plano de corte[cite: 2, 24].  
   * **Por que não é "zoom":** Mover a câmera ortográfica apenas translada o volume de visualização pelo mundo sem alterar o tamanho relativo dos objetos projetados

2. **Parâmetros equivalentes ao FOV na ortográfica:**  
   Os parâmetros `top`, `bottom`, `left` e `right` (definidos a partir de `alturaOrto` e do `aspect`) desempenham o papel equivalente ao `fov.  
   * **Teste com `alturaOrto`:** Duplicar a `alturaOrto` (de 8 para 16) **afasta** visualmente os objetos, pois amplia o volume do mundo capturado para caber na mesma área de tela.  
   * **Teste com `fov`:** Alterar o `fov` de 25° para 50° produz o mesmo efeito de **afastamento** visual (redução da ampliação).

3. **Esquecer de recalcular limites de proporção na janela:**  
   Ao redimensionar a janela sem recalcular `left` e `right` na câmera ortográfica, a cena sofre uma distorção geométrica visível (os cubos ficam esticados ou achatados). O mesmo achatamento ocorre na câmera perspectiva caso o parâmetro `aspect` não seja atualizado e recalculado via `updateProjectionMatrix()`, pois a razão do volume de visualização deixa de coincidir com as proporções da Viewport da janela[cite: 24].

---

### Atividade 2: O volume de visualização (frustum, planos near/far e cantos)

#### Reflexão e Prática
1. **Distância entre cantos e formato do volume ortográfico:**  
   * **Maior distância entre os métodos:** A maior diferença calculada entre os cantos obtidos pelo método analítico e pelo método inverso foi na ordem de $10^{-15}$ unidades (praticamente nula, decorrente da precisão de ponto flutuante).  
   * **Por que `unproject` funciona:** O método `.unproject()` aplica a matriz inversa da combinação de visão e projeção ($\mathbf{P} \cdot \mathbf{V})^{-1}$, mapeando as extremidades do cubo $[-1, 1]^3$ do Espaço de Referência Normalizado (SRN/NDC) de volta para suas posições correspondentes no Espaço de Referência do Universo (SRU).  
   * **Forma no volume ortográfico:** O volume resultante para a câmera ortográfica tem o formato de um **paralelepípedo reto-retângulo** (caixa retangular de lados paralelos).

2. **Variação dos planos `near` e `far`:**  
   * **Efeito geral:** Aumentar `near` desloca o plano de corte frontal para a frente, encurtando o frustum e descartando esferas próximas; aumentar `far` estende o plano traseiro, englobando mais esferas.  
   * **Condição `near > far`:** O frustum fica invertido e nenhuma esfera é classificada como visível.  
   * **Condição `near = 0`:** Causa indefinição matemática na matriz de projeção perspectiva (divisão por zero), fazendo com que o `CameraHelper` colapse/desapareça e a contagem de esferas zere.

3. **Classificação entre ortográfica e perspectiva:**  
   Sim, a função de classificação funcionou para ambos os modelos de câmera sem nenhuma modificação. Isso ocorre porque o método `.project()` transforma as coordenadas de ambos os tipos de câmera para o cubo unitário $[-1, 1]^3$ do SRN (NDC)[cite: 21, 27]. Na perspectiva, a coordenada $w$ varia proporcionalmente à profundidade $z$ para realizar a divisão perspectiva; na ortográfica, $w$ permanece cravado em $1.0$, mas em ambos os casos os pontos visíveis resultam dentro do intervalo $[-1, 1]$.

4. **Frustum assimétrico:**  
   O `CameraHelper` assume a forma de uma pirâmide obliqua/assimétrica inclinada para cima. As esferas que antes ficavam no canto superior da imagem permanecem ou entram no volume visível, enquanto as esferas do canto inferior são cortadas e saem da contagem.

---

### Atividade 3: Manipulação de câmeras: extrínsecos, intrínsecos e dolly zoom

#### Reflexão e Prática
1. **Classificação dos parâmetros extrínsecos e vetor `up`:**  
   * **`eye`:** Mover a câmera (altera a posição do olho/observador no espaço).  
   * **`at`:** Girar a câmera (reorienta a linha de visão).  
   * **`up`:** Girar a câmera (controla a inclinação/roll ao redor do eixo de visão).  
   * **`up` paralelo à direção de visão:** O produto vetorial para determinar o eixo lateral resulta em vetor nulo $(0, 0, 0)$, causando colapso na matriz de visualização e fazendo a imagem desaparecer da tela. O `OrbitControls` evita essa situação restringindo os limites do ângulo polar ($\phi$), impedindo que a câmera atinja exatamente $0^\circ$ ou $180^\circ$.

2. **Diferença de paralaxe (Dolly × Zoom):**  
   No **dolly** (movimento do parâmetro extrínseco `eye`), a mudança de posição da câmera altera a paralaxe: os prédios de fundo mudam de tamanho relativo em relação ao objeto em primeiro plano[. No **zoom** (modificação do parâmetro intrínseco `fov`), a posição espacial da câmera não muda, portanto a paralaxe permanece idêntica; o fundo e o primeiro plano expandem ou encolhem exatamente na mesma proporção.

3. **Efeito Dolly Zoom (Vertigo):**  
   * **Comportamento do alvo e do fundo:** O alvo principal manteve exatamente a mesma dimensão na tela, enquanto os prédios de fundo alteraram drasticamente de tamanho.  
   * **Sensação de profundidade:** Para $d$ pequeno (FOV grande), a sensação de profundidade é exagerada (efeito grande-angular) Para $d$ grande (FOV pequeno), a profundidade é achatada (efeito teleobjetiva).  
   * **Valores de FOV calculados:** Para $d = 4$, o FOV calculado foi de aproximadamente **$58.7^\circ$**; para $d = 40$, o FOV caiu para **$6.4^\circ$**.

4. **Comportamento na câmera ortográfica:**  
   Na câmera ortográfica, mover a câmera (dolly) **não** altera o tamanho dos objetos na tela. O tamanho só é alterado ao modificar a escala/zoom intrínseco da câmera (`orto.zoom`)[cite: 29, 30]. Mudar a posição $Z$ só faz um objeto desaparecer caso o deslocamento faça a geometria atravessar o plano `near` ou ultrapassar o plano `far`, saindo do volume da caixa de corte[.

---

### Atividade 4: O pipeline de visualização escrito à mão

#### Reflexão e Prática
1. **Diferença entre o pipeline manual e `Vector3.project()`:**  
   A maior diferença encontrada ao longo de todos os vértices foi da ordem de **$10^{-14}$ pixels** (praticamente zero, associada à precisão dos números de ponto flutuante). Se a diferença fosse superior a um pixel, a etapa com erro seria isolada exibindo com `console.table` as coordenadas intermediárias do vetor em cada espaço: $M \cdot p$ (Mundo), $V \cdot M \cdot p$ (Visão) e $P \cdot V \cdot M \cdot p$ (Clip Space).

2. **Troca da ordem para $M \cdot V \cdot P$:**  
   Ao aplicar a ordem incorreta $M \cdot V \cdot P$, as arestas desenhadas no Canvas 2D se projetaram caoticamente por toda a tela. Isso ocorre porque as transformações matriciais não são comutativas. Aplicar a matriz de projeção $P$ antes da matriz de visão $V$ destrói a interpretação geométrica do vetor.

3. **Valor de `clip.w` na câmera ortográfica:**  
   Na câmera ortográfica, o valor de `clip.w` é igual a **$1.0$** para todos os vértices[. Isso indica que a divisão por $w$ não altera os valores das coordenadas ($x/1 = x$), confirmando que a projeção ortográfica não possui escorço perspectiva[cite: 2, 31]. Os pontos e arestas desenhados pelo pipeline manual continuaram aderindo perfeitamente à imagem renderizada.

4. **Alteração de `fov` sem invocar `updateProjectionMatrix()`:**  
   * **Comportamento:** Os pontos projetados manualmente pelo Canvas 2D refletiram imediatamente a mudança do FOV, enquanto a imagem 3D renderizada pelo WebGL permaneceu congelada no estado antigo.  
   * **Motivo:** As funções do nosso pipeline em JS leram diretamente a variável `camera.fov` atualizada para realizar os cálculos no Canvas, ao passo que a renderização do Three.js/WebGL continuou utilizando a matriz de projeção antiga na GPU, que só é atualizada ao executar explicitamente `camera.updateProjectionMatrix()`].