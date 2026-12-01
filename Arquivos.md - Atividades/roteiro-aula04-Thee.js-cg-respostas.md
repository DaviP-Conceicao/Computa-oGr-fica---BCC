# Introdução ao Three.js – Parte I
## Roteiro de Atividades

- Nome: Davi Paulino
- Data: 24/08/2026



### 2.1 Atividade 1: {Configuração do ambiente de desenvolvimento Three.js com Vite}

- a: No package.json: Registrou a biblioteca como dependência de produção dentro do objeto "dependencies". Na pasta node_modules: Baixou e salvou todos os arquivos fonte da biblioteca Three.js e suas dependências internas para permitir o uso de import * as THREE from 'three'.

- b: rabalhar com 3D envolve calibrar manualmente posições de vértices, vetores de luz, ângulos de câmera, texturas e materiais. O hot reload reflete essas mudanças visualmente na mesma hora em que o arquivo é salvo, eliminando a perda de tempo de recarregar a página ou redefinir a navegação da cena.

# Prompt utilizado:

"Primeiro de tudo, voçe sabe o que é o Vite, Three em computação grafica? agora responda. O que causa o erro EADDRINUSE ao rodar npm run dev com Vite e como resolver?"

# Resposta
- Sim sei exatamente o que são o Vite, three na computação gráfica, O erro EADDRINUSE (Error: Address Already in Use) ocorre quando a porta de rede que o servidor local tenta ocupar (geralmente a 5173 ou 3000) já está sendo utilizada por outro processo ou aba de terminal aberta. Para resolver: Encerre o processo anterior que ainda está rodando pressionando Ctrl + C no terminal dele. Force uma nova porta passando a flag no comando: npx vite --port 3000."


###  2.2 Atividade 2: {Hello World em Three.js}

![alt text](<Captura de tela_2026-08-18_17-26-58.png>)

- 3 a: Com camera.position.z = 0.5: Como o cubo tem tamanho $1$ ($x, y, z$ de $-0.5$ a $+0.5$), a câmera fica posicionada exatamente na face frontal ou no interior do cubo. Por padrão, o Three.js não renderiza faces internas (Backface Culling), fazendo o cubo parecer sumir ou preencher a tela inteira cortado pelo plano de corte próximo (near clipping plane). Com camera.position.z negativo (ex: -5): A tela fica totalmente preta. Por padrão, a câmera olha no sentido negativo do eixo Z (para frente). Ao colocá-la em $z = -5$, ela passa a olhar de $-5$ em direção a $-6, -7\dots$, virando de costas para o cubo que está na origem $(0, 0, 0)$

- b: Apoio de IA (Por que o render é explícito?):

# Prompt: 
" Por que o Three.js exige chamar renderer.render(scene, camera) explicitamente em vez de desenhar a cena automaticamente ao instanciar objetos?"

# Resposta
- "O Three.js separa a criação dos dados (a árvore de objetos da cena) do processo de desenho na GPU. Desenhar automaticamente a cada objeto criado causaria perda drástica de desempenho, pois a GPU seria acionada repetidamente a cada vértice ou malha adicionada. A renderização explícita permite que você adicione ou mova centenas de objetos e processe tudo em uma única passagem (draw call batching), além de possibilitar o uso de múltiplas câmeras ou pós-processamento de imagem antes de desenhar o quadro final

- Basicamente, é por 2 motivos: desempenho e controle. Se o Three.js desenhasse a tela a cada new Mesh() ou scene.add(), o computador travaria tentando redesenhar a tela dezenas de vezes por segundo durante o carregamento. Ai vem o render.render(scene, camera), isso monta a cena inteira na memoria é só depois manda para a placa de video.
