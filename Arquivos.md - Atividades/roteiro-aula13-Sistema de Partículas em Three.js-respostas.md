# Sistema de Partículas em Three.js
## Roteiro de Atividades

- Nome: Davi Paulino Conceição
- Data:  03/11/26


### Atividade 1: {Um mundo virtual com textura HDR e chão}

**1.**
A propriedade `scene.background` controla apenas o que é desenhado no fundo da câmara (o céu visual). A propriedade `scene.environment` define o mapa de iluminação global da cena (Image-Based Lighting), fazendo com que todos os materiais PBR (como o chão) reflitam as luzes e cores contidas na textura HDR. Atribuir a mesma textura a ambas garante que a iluminação dos objetos corresponda ao céu visível.

**2.**
Sem o mapeamento definido, o fundo colapsa numa cor sólida ou exibe a textura de forma distorcida. O Three.js precisa do `EquirectangularReflectionMapping` para saber matematicamente como "dobrar" a imagem plana (2D) 360 graus em torno da cena para formar a esfera ambiental correta.

---

## Atividade 2: Incluindo Neblina
**1.**
Não, a neblina não afeta o skybox/background da cena, afetando apenas as geometrias físicas (como o chão). Por isso, se a cor da neblina não for idêntica à cor do horizonte da textura do céu (ex: um azul escuro noturno `0x0b1020`), o chão desaparecerá para uma cor divergente antes de chegar ao horizonte, quebrando a ilusão de profundidade.

**2.**
A `Fog` linear cresce de forma constante entre uma distância mínima (perto) e máxima (longe). A `FogExp2` aumenta exponencialmente com a distância, simulando névoa física mais realista que engole os objetos rapidamente. Na neblina exponencial, os parâmetros de perto e longe deixam de existir, sendo substituídos por um único parâmetro de `density` (densidade).

---

## Atividade 3: Uma partícula com textura
**1.**
O Three.js desenha pontos como quadrados perfeitos (sprites). Sem ativar a transparência, os pixels pretos ou invisíveis da imagem são desenhados de forma sólida. O canal Alfa (Canal A no formato RGBA) do ficheiro PNG é o responsável por ditar a opacidade de cada pixel, e só é ativado com `transparent: true`.

**2.**
O objeto `THREE.Points` é renderizado como *billboards* (painéis 2D) que giram automaticamente na placa gráfica para olhar diretamente para o eixo Z da câmara. Quando `sizeAttenuation: true` está ativo, a partícula obedece à perspetiva: fica maior quando a câmara se aproxima e menor quando se afasta. Se for `false`, a estrela mantém o mesmo tamanho absoluto em pixels no ecrã independentemente da distância.

---

## Atividade 4: Sistema de nuvens
**1.**
Com `depthWrite: true`, a primeira nuvem renderizada regista a sua distância no *Z-buffer*. Se uma nuvem que estiver mais atrás (mais longe) for desenhada a seguir, a placa gráfica descarta os seus pixels ao cruzar com a área quadrada invisível (canal alfa) da nuvem da frente, criando recortes grosseiros (bordas quadradas pretas). Definir `depthWrite: false` impede as partículas transparentes de atualizarem o *Z-buffer*, permitindo que se sobreponham suavemente.

**2.**
Como as nuvens são geometrias renderizadas na cena, elas sofrem a influência da neblina (`FogExp2`). As nuvens mais distantes têm os seus tons misturados com a cor da neblina e desaparecem na névoa, melhorando o efeito de atmosfera e profundidade.

---

## Atividade 5: Animando as partículas
**1.**
A chuva congela imediatamente. O Three.js otimiza a renderização enviando os *buffers* de posições (`Float32BufferAttribute`) da CPU para a placa gráfica (GPU) apenas na primeira vez. Alterar a array local em JavaScript não afeta a GPU; é obrigatório definir `needsUpdate = true` para sinalizar ao WebGL que o array de dados foi alterado e precisa ser transferido novamente para a placa gráfica neste quadro.

**2.**
Multiplicar por `delta` (o tempo em segundos entre os quadros) garante que a animação corra à mesma velocidade física em qualquer computador, quer ele renderize a 30 FPS ou a 144 FPS. Se fosse um valor fixo, as gotas cairiam muito mais rápido em monitores com taxas de atualização maiores. Se não fossem reiniciadas, as gotas cairiam para o infinito no eixo Y negativo (atravessando o chão) e a chuva desapareceria do ecrã numa fração de segundos.