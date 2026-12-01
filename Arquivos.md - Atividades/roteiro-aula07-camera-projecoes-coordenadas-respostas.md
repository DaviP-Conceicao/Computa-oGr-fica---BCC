# Coordenadas, Câmeras e Projeções
## Roteiro de Atividades

- **Aluno:** Davi Paulino Conceição
- **Data:** 15/09/2026

---

### Atividade 1: Setup do projeto e cena mínima (SRU e SRO)

#### Questões de Reflexão e Prática

1. **Se o cubo fosse filho direto da cena (sem o grupo intermediário), o valor de `cubo.position` (SRO) e o valor retornado por `getWorldPosition()` (SRU) seriam sempre numericamente iguais?**
   Sim. A `Scene` é o nó raiz do grafo de cena e não possui transformações próprias de posição, rotação ou escala (sua matriz de modelo é a matriz identidade $I$). Quando um objeto é filho direto da cena, seu referencial local (SRO) coincide exatamente com o referencial global (SRU).

2. **Qual seria o SRO de um objeto complexo formado por várias peças? Ele é único para toda a hierarquia ou existe um SRO por objeto?**
   Não existe um único SRO para toda a hierarquia. Cada objeto ou peça em uma cena 3D possui o seu próprio SRO local, cujas coordenadas são relativas ao seu nó pai direto. Por exemplo, em um braço robótico, a garra possui seu SRO relativo ao antebraço, e o antebraço possui seu SRO relativo ao ombro.

3. **Investigação com apoio de IA: Diferença entre *object space*, *model space* e *world space***

   * **Prompt utilizado:**
     > "Na documentação de motores gráficos como Three.js, Unity e Unreal Engine, qual é a diferença conceitual entre os termos object space, model space e world space? Eles são sinônimos?"

   * **Resposta gerada pela IA:**
     > "Os termos Object Space e Model Space são sinônimos. Ambos se referem ao sistema de coordenadas local e privado do objeto 3D, cuja origem (0,0,0) costuma ser definida no software de modelagem (como o Blender). World Space (SRU) refere-se ao sistema de coordenadas global absoluto da cena. A transformação de um ponto do Object/Model Space para o World Space ocorre pela multiplicação da Matriz de Modelo ($M_{\text{world}} = M_{\text{parent}} \times M_{\text{local}}$)."

   * **Minha resposta:**
     > O Object Space e Model Space são termos que representam os sistemas de coordenadas do objeto desde o começo dele. O World Space é o espaço onde são mostrados os objetos após as transformações.

---

### Atividade 2: Definindo a câmera manualmente, sem controles

#### Questões de Reflexão e Prática

1. **Por que alterar apenas `camera.position` pode fazer o objeto sair do quadro, mesmo o objeto não tendo se movido?**
   A câmera em um ambiente 3D possui dois atributos independentes: sua posição no espaço e sua orientação (direção do vetor de visão). Ao alterar apenas a posição sem reorientar a câmera, o seu cone de visão (*frustum*) passa a apontar para uma região vazia do espaço, fazendo o objeto sair do enquadramento.

---

### Atividade 3: Parâmetros extrínsecos (eye, at e up)

#### Questões de Reflexão e Prática

1. **Por que alterar `at` girou a câmera em vez de movê-la, enquanto alterar `up` produziu um efeito de inclinação (*roll*)?**
   O vetor `at` define o ponto alvo no espaço para onde a linha de visão ($\vec{n} = \text{normalize}(eye - at)$) aponta. Alterá-lo muda a direção de relance da câmera (movimento de *yaw*/*pitch*). Já o vetor `up` estabelece qual direção o observador considera "para cima", controlando a rotação ao redor do próprio eixo de visão (efeito de rolagem ou *roll*).

2. **Por que o vetor `up` deve ser idealmente perpendicular à direção de visão?**
   Para evitar erros de precisão numérica durante o produto vetorial. O Three.js reortogonaliza o vetor `up` calculando $\vec{v} = \vec{n} \times \vec{u}$. Se o `up` fornecido estiver muito inclinado ou quase paralelo à linha de visão, pequenos erros de ponto flutuante podem distorcer o resultado visual ou causar instabilidade na orientação.

3. **Investigação com apoio de IA: Vetor `up` paralelo à direção de visão**

   * **Prompt utilizado:**
     > "O que acontece matematicamente e visualmente em APIs gráficas como Three.js/WebGL se o vetor UP da câmera for definido exatamente paralelo à direção de visão (at - eye)?"

   * **Resposta gerada pela IA:**
     > "Se o vetor up for paralelo à direção de visão $\vec{n}$, o produto vetorial $\vec{u} = \vec{up} \times \vec{n}$ resulta no vetor nulo $(0,0,0)$. Como não é possível normalizar o vetor nulo (divisão por zero), a matriz de visualização torna-se inválida contendo valores NaN, fazendo a câmera falhar e o renderizador deixar de exibir a cena."

   * **Minha resposta:**
     > Se o vetor `up` for paralelo à direção em que a câmera olha, o produto vetorial que descobre o lado direito dá zero. Sem conseguir definir o que é "direita" e "esquerda", a matriz da câmera quebra e gera valores inválidos.

---

### Atividade 4: Construindo a matriz de visualização (view matrix) manualmente

#### Questões de Reflexão e Prática

1. **A matriz V calculada manualmente coincidiu com `camera.matrixWorldInverse`?**
   Sim, os valores calculados manualmente no vetor V coincidiram com o array obtido em `camera.matrixWorldInverse.elements`. O Three.js gera a matriz de visualização justamente ao inverter a matriz de mundo da câmera, onde $V = R \cdot T$, sendo $R$ formada pelos vetores ortonormais das linhas ($u, v, n$) e $T$ a translação negativa da posição do observador ($-eye$).

---

### Atividade 5: Introduzindo o OrbitControls

#### Questões de Reflexão e Prática

1. **Qual dos três parâmetros extrínsecos o OrbitControls mantém fixo ao orbitar com o botão esquerdo?**
   Mantém fixo o parâmetro `at` (representado por `controles.target`).

2. **Ao usar o botão direito (pan) e o scroll (zoom), quais parâmetros mudam?**
   * **Pan (Botão Direito):** Move simultaneamente tanto o `target` (`at`) quanto a `position` (`eye`), deslocando o plano de visão lateralmente.
   * **Zoom (Scroll):** Altera a distância entre `eye` e `target`, modificando o vetor `camera.position` ao longo do raio de visão sem alterar o ponto `target`.

3. **Investigação com apoio de IA: Coordenadas esféricas no OrbitControls**

   * **Prompt utilizado:**
     > "Como o OrbitControls do Three.js utiliza coordenadas esféricas (raio, azimute, ângulo polar) em torno do ponto target para calcular a nova posição da câmera?"

   * **Resposta gerada pela IA:**
     > "O OrbitControls converte a posição da câmera em relação ao target para coordenadas esféricas $(r, \theta, \phi)$, onde $r$ é a distância (zoom), $\theta$ é o ângulo azimutal (rotação horizontal) e $\phi$ é o ângulo polar (elevação vertical). A cada movimento do mouse, os ângulos são atualizados e convertidos de volta para coordenadas cartesianas $(x, y, z)$ aplicando as fórmulas $x = r \cdot \sin(\phi) \cdot \sin(\theta)$, $y = r \cdot \cos(\phi)$, e $z = r \cdot \sin(\phi) \cdot \cos(\theta)$ somadas ao vetor target."

   * **Minha resposta:**
     > O OrbitControls calcula a distância da câmera até o centro. Depois ele converte esses ângulos em coordenadas $(x, y, z)$ usando seno e cosseno para reposicionar a câmera ao redor do objeto.

---

### Atividade 6: Yaw, pitch e roll da câmera

#### Questões de Reflexão e Prática

1. **Qual dos três movimentos (yaw, pitch, roll) corresponde ao movimento horizontal e vertical do botão esquerdo do OrbitControls?**
   * **Arrasto Horizontal:** Corresponde ao **Yaw** (rotação em torno do eixo $Y$ do mundo / vetor vertical).
   * **Arrasto Vertical:** Corresponde ao **Pitch** (rotação em torno do eixo $X$ local da câmera / vetor lateral).