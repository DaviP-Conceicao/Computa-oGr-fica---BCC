# Grafo de Cena – Parte I
## Roteiro de Atividades

- **Aluno:** Davi Paulino Conceição
- **Data:** 01/09/2026

---

### Atividade 1: Explorando o Grafo de Cena no Three.js Editor

#### Questões de Reflexão e Prática

1. **Ao rotacionar o grupo `Sistema`, o que aconteceu com as posições de `Corpo` e `Satelite`? Explique em termos de coordenadas locais versus globais.**
   As coordenadas locais de `Corpo` ($x = 2$ relativo a `Sistema`) e `Satelite` ($x = 1$ relativo a `Corpo`) mantiveram-se inalteradas. Porém, as coordenadas globais (do mundo) de ambos mudaram. Isso acontece porque a posição global de qualquer objeto em um grafo de cena é calculada pela multiplicação das matrizes de transformação de todos os seus nós ancestrais ($Pai \times Filho \times Neto$). Ao girar a origem do nó pai (`Sistema`), seus descendentes são transladados pelo espaço global descrevendo um arco orbital.

2. **Se você excluir o objeto `Corpo` no outliner, o que acontece com `Satelite`?**
   Ao excluir o nó `Corpo`, o objeto `Satelite` também é removido da cena automaticamente. Isso ocorre porque o grafo de cena é uma estrutura em árvore: ao deletar um nó pai, toda a subárvore de descendentes ligada a ele é descartada.

---

### Atividade 2: Setup do Projeto e Primeira Cena com Vite + Three.js

#### Questões de Reflexão e Prática

1. **Ao inspecionar `scene.children` no console, o que você encontrou além do seu mesh? Por que a `Scene` já é, em si, um nó do grafo de cena?**
   Em um setup básico limpo, encontramos uma `Array` contendo o `Mesh` recém-adicionado. Caso houvesse luzes instaladas, elas também estariam nesta lista. A `Scene` é o nó raiz (*root*) do grafo de cena porque ela herda diretamente da classe `THREE.Object3D`. Por ser uma subclasse de `Object3D`, a `Scene` possui nativamente a propriedade `children` (um array de filhos) e os métodos `add()` e `remove()`, permitindo sustentar toda a hierarquia de objetos 3D da aplicação.

2. **O que acontece visualmente se você comentar a linha `renderer.render(scene, camera)` dentro de `animate`, mas mantiver o `requestAnimationFrame`?**
   Visivelmente a tela fica completamente estática (exibindo apenas a cor de fundo azul-escura `0x1a1a2e`), e nenhuma animação é exibida. O Three.js não desenha a cena automaticamente. O renderizador WebGL é passivo e necessita da instrução explícita `renderer.render(scene, camera)` a cada quadro dentro do loop para calcular as transformações atualizadas dos objetos em memória e desenhá-las na tela.