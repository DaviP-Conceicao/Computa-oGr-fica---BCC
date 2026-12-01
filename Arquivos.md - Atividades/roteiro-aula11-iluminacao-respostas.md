

# Iluminação em Three.js
## Roteiro de Atividades

- Nome: Davi Paulino Conceição
- Data:  20/10/2026

### Atividade 1: Luz ambiente, luz direcional e a resposta dos materiais

1. **MeshBasicMaterial vs MeshLambertMaterial:**
   A esfera com `MeshBasicMaterial` aparece como um disco de cor plana porque este material ignora completamente a iluminação da cena; ele simplesmente colore todos os pixels de maneira uniforme com a cor especificada[cite: 34]. O `MeshLambertMaterial` possui a capacidade de calcular o modelo de reflexão difusa de Lambert, onde a intensidade da cor varia dependendo de como o ângulo da luz atinge a superfície da geometria, gerando o gradiente de sombra que confere volume 3D[cite: 34].

2. **Luz ambiente em 0 e movimento da Luz Direcional:**
   Com a luz ambiente em `0`, a face da esfera Lambert voltada para o lado oposto da luz direcional fica completamente preta, pois não há luz indireta preenchendo as sombras[cite: 35]. Se a luz direcional for movida para `(0, 0, -5)` (atrás das esferas), a normal da superfície frontal (voltada para a câmera) estará apontando na direção oposta à emissão da luz[cite: 35]. Como o ângulo entre a normal da superfície e o vetor da direção da luz é maior que 90 graus, o produto escalar é negativo ou nulo, o que significa que nenhuma luz difusa atinge as faces frontais.

3. **Luz Azul (0x4488ff) sobre Material Laranja (0xff8800):**
   O cálculo da iluminação difusa envolve a multiplicação componente a componente dos canais RGB da luz e do material[cite: 35]. O material laranja reflete intensamente o canal vermelho e medianamente o verde, mas absorve o azul[cite: 35]. A luz azul, por sua vez, emite fortemente no canal azul e tem baixíssimos valores em vermelho e verde[cite: 35]. Ao multiplicar esses canais, o resultado final terá intensidades muito baixas em todos os espectros (ex: alto vermelho do material $\times$ baixo vermelho da luz $=$ valor baixo), resultando em uma região iluminada quase preta ou acinzentada escura[cite: 35].


### Atividade 2: Luzes pontual e spot com animação independente de frame-rate

#### Reflexão e Prática
1. **Troca da luz Pontual por Direcional na trajetória orbital:**
   Com a luz pontual (`PointLight`), a iluminação gera um círculo focalizado de brilho que caminha localmente sobre o chão e o cubo conforme a esfera da luz se desloca. Ao trocar pela luz direcional (`DirectionalLight`), toda a cena acende e apaga de forma global e uniforme, alterando o ângulo das sombras de maneira constante por todo o plano. Isso ocorre porque a propriedade `position` de uma `DirectionalLight` não especifica a localização física de uma lâmpada, mas sim o **vetor de direção** global de onde vêm os raios de luz paralelos (como a luz do Sol vinda do infinito).

2. **Diferença de Intensidades, Distance e Decay:**
   As luzes `PointLight` e `SpotLight` simulam fontes de iluminação pontuais reais, sofrendo atenuação de intensidade à medida que a luz se espalha pelo espaço (lei do inverso do quadrado da distância na iluminação baseada em física). Já a luz direcional não perde energia ao longo da distância, exigindo valores menores para iluminar o mesmo cenário.
   * **`distance`:** Define o raio máximo de alcance da luz (além deste limite a luz não é calculada, otimizando o desempenho).
   * **`decay`:** Define a taxa matemática com que a intensidade da luz diminui com a distância (o valor `2` corresponde ao decaimento físico real no espaço 3D).

### Atividade 3: Brilho especular e sombras projetadas

#### 
1. **Diferença visual entre Lambert, Phong e Standard e dependência da câmera:**
   * **`MeshLambertMaterial`:** Apresenta superfície totalmente fosca, calculando apenas a reflexão difusa[cite: 36, 38].
   * **`MeshPhongMaterial`:** Adiciona um ponto de brilho especular denso e bem definido (*highlight*), simulando superfícies plásticas ou polidas[cite: 36, 38].
   * **`MeshStandardMaterial`:** Utiliza um modelo baseado em física (PBR), controlando a dispersão do brilho especular por meio da aspereza (`roughness`) e do tom metálico (`metalness`)[cite: 36].
   * **Dependência da câmera:** A componente difusa reflete a luz igualmente em todas as direções a partir do ponto de impacto; portanto, sua cor não muda conforme o ponto de vista do observador[cite: 38]. A componente especular simula a reflexão espelhada direta da luz: o brilho intenso só é visível se a luz refletida rebater na superfície e viajar exatamente na direção da lente da câmera[cite: 38].

2. **Esquecimento das propriedades de sombra e separação de configurações:**
   * Se o `receiveShadow` for esquecido no chão, as sombras das esferas não serão desenhadas sobre a superfície plana[cite: 37].
   * Se o `castShadow` for omitido nas esferas, a luz as atravessará matematicamente sem registrar bloqueio de iluminação[cite: 37].
   * O Three.js exige habilitar as configurações separadamente no `renderer`, na `luz` e nos `objetos` porque a geração de sombras por *Shadow Mapping* exige que a cena inteira seja renderizada sob a perspectiva de cada fonte emissora de sombras[cite: 37]. Ativar essa renderização globalmente em todos os objetos e luzes sem controle destruiria a taxa de quadros (FPS) da aplicação[cite: 37].

3. **Papel de `mapSize`, `near` e `far` na Shadow Camera:**
   * **`mapSize`:** Define a resolução da textura 2D (*shadow map*) em que a profundidade da cena vista pela luz é gravada[cite: 37]. Reduzir a resolução (como 64x64) faz com que cada pixel da sombra ocupe uma área grande no mundo, gerando bordas serrilhadas (*aliasing*)[cite: 37].
   * **`near` e `far`:** Delimitam o volume (frustum) próximo e distante no qual a câmera interna da luz calcula a profundidade das sombras[cite: 37]. Se um objeto estiver fora do intervalo mantido por esses dois planos, ele não projetará nem receberá sombras[cite: 37]. Além disso, manter esses limites ajustados maximiza a precisão do *buffer* de profundidade, evitando artefatos gráficos severos[cite: 37].