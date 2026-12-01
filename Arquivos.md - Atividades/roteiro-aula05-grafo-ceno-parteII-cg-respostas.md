# Grafo de Cena – Parte II
## Roteiro de Atividades

- **Aluno:** Davi Paulino Conceição
- **Data:** 01/09/2026

---

### Atividade 3: Construindo uma hierarquia de meshes com Object3D e Group

#### Questões de Reflexão e Prática

1. **Por que a Lua acompanha o movimento orbital da Terra mesmo sem nenhuma linha de código alterando `lua.position` ou `lua.rotation` diretamente?**
   A Lua é um nó filho direto da Terra (`terra.add(lua)`). No grafo de cena, a matriz de transformação global de um nó filho é resultado do produto matricial das transformações de todos os seus ancestrais ($M_{\text{global}} = M_{\text{ancestrais}} \times M_{\text{local}}$). Quando o grupo `orbitaTerra` ou o nó `terra` alteram sua posição ou rotação, esse movimento se propaga automaticamente em cascata para a Lua, cujo espaço de coordenadas locais permanece fixo a $x = 0.8$ em relação à origem da Terra.

2. **Se você chamasse `sistemaSolar.add(lua)` em vez de `terra.add(lua)`, o que mudaria no comportamento da Lua durante a animação?**
   A Lua passaria a ser filha direta do `sistemaSolar` (irmã do Sol e do grupo `orbitaTerra`). Com isso, ela ficaria imóvel na posição $x = 0.8$ em relação ao Sol, sem acompanhar a Terra em sua órbita e sem orbitar ao redor da Terra.

---

### Atividade 4: Explorando geometrias, materiais e travessia do grafo com `traverse()`

#### Questões de Reflexão e Prática

1. **Qual foi a diferença visual entre os objetos com `MeshBasicMaterial`/`MeshNormalMaterial` e os objetos com `MeshStandardMaterial`/`MeshPhongMaterial` quando a luz da cena foi alterada?**
   O `MeshBasicMaterial` (cor plana) e o `MeshNormalMaterial` (cores baseadas nos vetores normais) ignoram completamente as luzes da cena e mantêm seu brilho e cor constantes independentemente da iluminação. Já o `MeshStandardMaterial` e o `MeshPhongMaterial` exigem fontes de luz para calcular sombras, reflexos e sombreamento. Sem luz na cena, eles ficariam totalmente pretos.

2. **No passo 4, por que foi necessário verificar `objeto.isMesh` antes de rotacionar cada item visitado por `traverse()`?**
   O método `traverse()` é recursivo e visita todos os nós da subárvore, incluindo o próprio nó raiz do grupo (`galeria`). Se não filtrássemos com `objeto.isMesh`, a rotação seria aplicada também ao objeto `THREE.Group`. Isso faria com que o grupo inteiro girasse ao redor do seu centro acumulando rotação extra além da rotação individual de cada objeto.

3. **Investigação com apoio de IA: Custo de desempenho e memória (Instâncias Únicas vs. Reutilização)**

   * **Prompt utilizado:**
     > "Qual a diferença de desempenho e consumo de memória em Three.js/WebGL entre criar instâncias únicas de geometrias e materiais para cada objeto versus compartilhar/reutilizar a mesma instância de geometria e material entre múltiplos meshes?"

   * **Resposta gerada pela IA:**
     > "Criar instâncias únicas para cada mesh exige alocar buffers de vértices separados na VRAM da GPU e força a execução de múltiplas chamadas de desenho (*draw calls*) com trocas frequentes de estado do shader (*shader switching*). Quando você compartilha a mesma instância de `BufferGeometry` e `Material` entre centenas de meshes, a GPU reutiliza os dados de vértices e o programa de shader já carregados na VRAM. Isso reduz drasticamente o consumo de memória de vídeo e permite otimizações como o *Instanced Rendering* (`THREE.InstancedMesh`), aumentando a taxa de quadros (FPS)."

   * **Minha resposta:**
     > Criar uma geometria e um material para cada objeto gasta muita memória da placa de vídeo (VRAM) e deixa o jogo ou aplicação pesada porque a GPU precisa trocar de instrução a todo momento.