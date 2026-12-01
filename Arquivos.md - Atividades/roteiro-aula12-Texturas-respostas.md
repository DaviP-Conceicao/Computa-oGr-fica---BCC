# Texturas
## Roteiro de Atividades

- Nome: Davi Paulino Conceição
- Data:  03/11/26


### Atividade 1: {Carregando uma textura com TextureLoader}


# Relatório: Atividade 1 - Carregando uma textura com TextureLoader

### 1. 
Ao remover a linha `textura.colorSpace = THREE.SRGBColorSpace;`, a textura passa a ser exibida com cores lavadas, pálidas e com contraste incorreto.
Ficheiros de imagem convencionais (como JPEGs ou PNGs) são codificados no espaço de cor sRGB. O Three.js realiza todos os seus cálculos internos de iluminação no espaço de cor Linear. Quando definimos `colorSpace = THREE.SRGBColorSpace`, o Three.js converte corretamente os valores de cor de sRGB para Linear durante a renderização. Sem essa linha, os dados sRGB são interpretados como se já fossem lineares, resultando numa imagem com perda de saturação e brilho alterado.

---

### 2. 
Ao trocar o `MeshStandardMaterial` por `MeshBasicMaterial` e remover a luz ambiente da cena, o cubo continua a ser renderizado perfeitamente e a textura permanece 100% visível.

O `MeshBasicMaterial` é um material não-iluminado (*unlit*). Ele ignora qualquer fonte de luz na cena e mapeia os pixels da imagem diretamente na geometria. Já o `MeshStandardMaterial` é um material PBR (baseado em física) que depende obrigatoriamente de luzes para calcular o sombreamento e a refletividade da superfície.

---

### 3.
Se o caminho fornecido em `loader.load()` estiver incorreto, a cena **não para de funcionar** e o ciclo de animação continua a correr normalmente.

O `TextureLoader` executa o carregamento de forma assíncrona. Se o ficheiro não for encontrado no servidor, o navegador regista um erro HTTP `404 (Not Found)` na consola de desenvolvedor (F12). Como a textura falha ao carregar, o canal de mapa (`map`) do material permanece nulo/vazio, e a geometria é exibida com a cor padrão do material (ou preta), sem interromper a renderização do programa.

### Atividade 2: {Aplicando uma textura em um chão}

### 1.
Se a linha de rotação for comentada, o chão aparece na vertical ("em pé"), perpendicular ao observador como se fosse uma parede de fundo cortando a caixa ao meio.
No Three.js, a geometria `PlaneGeometry` é criada por padrão orientada no plano XY (vertical). Para transformá-la num chão horizontal (plano XZ), é necessário aplicar uma rotação de $-90^\circ$ ($-\pi/2$ radianos) em torno do eixo X.

---

### 2.
A repetição em mosaico deixa de funcionar. A textura aparece esticada apenas numa fração do plano ou com os pixels da sua borda estendidos indefinidamente (*clamp*). O modo de envelopamento padrão das texturas em Three.js é `THREE.ClampToEdgeWrapping`. Sem alterar explicitamente as propriedades `wrapS` (eixo U/horizontal) e `wrapT` (eixo V/vertical) para `THREE.RepeatWrapping`, o motor gráfico ignora a instrução de repetição em ladrilho e simplesmente fixa a cor do último pixel da borda para preencher o resto do material.

---

### 3.
O novo valor de `repeat` deve ser alterado para **`(16, 16)`**.
No chão original de 10 x 10 unidades com `repeat.set(4, 4)`, temos uma densidade de $4 / 10 = 0,4$ repetições da textura por unidade espacial. Para manter a mesma escala física das tábuas de madeira num chão 4 vezes maior ($40 \times 40$), devemos quadruplicar a quantidade de repetições: $40 \times 0,4 = 16$ repetições em cada direção (`textura.repeat.set(16, 16)`).


### Atividade 3: {Montando um skybox com textura da internet}

### 1.
Ao trocar a ordem de `px.jpg` (direita) e `nx.jpg` (esquerda) na chamada do `cubeLoader.load()`, as paredes laterais direita e esquerda do cubo do fundo são invertidas. Ao rodar a câmara, a continuidade visual do cenário é quebrada nas junções verticais, gerando costuras ("emendas") visíveis onde os elementos do horizonte deixam de se alinhar.

---

### 2.
AUMENTAR o limite de distância da câmara além do plano de corte distante (`far = 1000`) **não afeta nem corta a renderização do skybox**.
No Three.js, quando uma `CubeTexture` é atribuída a `scene.background`, ela é renderizada utilizando um algoritmo interno especial. O mapa de cubos é desenhado no fundo antes de todos os objetos da cena, ignorando a posição de translação da câmara e mantendo o skybox infinitamente afastado. Desta forma, o skybox nunca sai do tronco de visualização (*frustum*) da câmara.

---
### 3.
Se a linha `envMap: skybox` for removida, a esfera perde completamente a capacidade de refletir o cenário e passa a ser exibida como uma esfera cinzenta ou preta, sem brilho reflexivo. No modelo de iluminação baseado em física (PBR) do `MeshStandardMaterial`, a propriedade `metalness: 1.0` indica que a superfície deve agir como um condutor metálico que reflete o ambiente ao seu redor. No entanto, sem um mapa de ambiente (`envMap` ou `scene.environment`), o motor gráfico não tem nenhuma informação visual ou mapa de radiação para projetar na superfície, resultando numa ausência de reflexos.