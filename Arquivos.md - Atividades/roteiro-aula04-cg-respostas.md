# html, css, javascript
## Roteiro de Atividades

- Nome: Davi Paulino
- Data: 18/08/2026



### 3.1 Atividade 1 : Atividade 1: HTML, CSS e a tag canvas

### 7 - (a) Atributos HTML vs. CSS no Canvas (e relação com Three.js)

* **Atributos HTML (`width`/`height`):** Definem a **resolução interna de desenho** (quantidade real de pixels do buffer gráfico).
* **CSS (`width`/`height`):** Define apenas o **tamanho de exibição visual** do elemento na tela.
* **Importância no Three.js:** Se o tamanho CSS for diferente da resolução HTML, o navegador esticará ou comprimirá a imagem renderizada, gerando um resultado borrado, pixelado ou com proporção (*aspect ratio*) distorcida. No Three.js, é preciso ajustar a resolução interna (`renderer.setSize(w, h)`) para casar com a dimensão física da tela.

---

### (b) Por que obter o contexto (`getContext("2d")`)?

- O elemento `<canvas>` em si é apenas uma tela em branco (uma área de superfície). O **contexto** é a API/ferramenta gráfica que fornece os métodos de desenho (linhas, retângulos, cores, matrizes de transformação). Sem o contexto (seja `"2d"`, `"webgl"` ou `"webgl2"`), não há como enviar comandos de pintura para o buffer do canvas.

---

### (c) Unidades `vw` e `vh`

* **`vw` (Viewport Width):** Unidade relativa que representa **1% da largura** da janela de visualização (*viewport*). Logo, `100vw` equivale a 100% da largura da tela.
* **`vh` (Viewport Height):** Unidade relativa que representa **1% da altura** da janela de visualização. Logo, `100vh` equivale a 100% da altura da tela.

---

### (d) Atributos `defer` e `type="module"`

* **`defer`:** Instruí o navegador a baixar o arquivo `.js` em segundo plano enquanto carrega o HTML, mas executa o script **apenas depois que o DOM estiver totalmente montado**, garantindo que elementos da página já existam na memória sem bloquear o carregamento.
* **`type="module"`:** Declara o script como um Módulo JavaScript moderno (ESM). Permite o uso de `import` e `export`, roda automaticamente em modo estrito (*strict mode*), impede a poluição do escopo global e já possui o comportamento assíncrono similar ao `defer` por padrão.

---

### (e) Funcionamento do `addEventListener`

#### 1. Primeiro Parâmetro (Nome do Evento)
- Indica qual ação do usuário ou do sistema a ser "ouvida":
* **`'input'`:** Disparado em tempo real sempre que o valor de um campo (como o seletor de cor ou campo de texto) é alterado.
* **`'keydown'`:** Disparado no momento exato em que qualquer tecla do teclado é pressionada.

**Outros exemplos comuns:**
* **`'click'`:** Disparado ao clicar com o ponteiro do mouse sobre o elemento.
* **`'mousemove'`:** Disparado continuamente quando o cursor do mouse se move sobre o elemento.
* **`'resize'`:** Disparado quando a janela do navegador altera de tamanho.
* **`'submit'`:** Disparado no envio de um formulário.

#### 2. Segundo Parâmetro (Função Callback)
- Neste contexto, a função é um **callback** porque é passada como parâmetro para ser executada "de volta" (*call back*) **apenas quando o evento especificado de fato acontecer**. O código não executa a função imediatamente; ele a registra e aguarda a interação do usuário.


## 3.2 Atividade 2: Fundamentos do Node.js e por que usar o Vite
1.  O node é um ambiente de execução em JavaScript que permite executar o codigo fora do navegador do lado de um servidor backend.
- Não é usado para rodar páginas no navegador, mas sim para criar servidores web.
- Diferença de ambiente:
- Navegador: Possui APIs voltadas para interface do usuário e manipulação da página (DOM/HTML, objetos window e document). Por segurança, não tem acesso direto ao sistema de arquivos local.
- Node.js: Não possui DOM/HTML

2. - npm É o gerenciador de pacotes padrão do Node.js. Funciona como uma biblioteca ou repositorios
- package.json: É o manifesto do projeto. Armazena as configurações do projeto, scripts executáveis
- package-lock.json: Registra a árvore de dependências exata que foi instalada, travando as versões específicas de verificação de cada pacote.

3. É o diretório físico onde o npm baixa e armazena todo o código das bibliotecas de terceiros instaladas para o projeto.
-  Ele não vai para o git por conta  de tamnaho exessivo, dependencias de sistema e tambem redundancia.

# Parte 3 

- 1 É o sistema nativo do JavaScript para organizar o código em arquivos separados, permitindo reutilizar funções, objetos ou variáveis
- e a falha é por  questões de segurança, os navegadores bloqueiam a leitura de Módulos ES carregados diretamente pelo sistema de arquivos local (file://)
 
- 2 O No Desenvolvimento (Dev Server): Cria um servidor HTTP local (http://localhost:5173). O navegador solicita os arquivos via protocolo HTTP (resolvendo o erro de CORS) e o Vite entrega os módulos dinamicamente conforme necessário, atualizando a tela instantaneamente (HMR) ao salvar alterações no código.
- Na Produção (Build): Processa e otimiza todo o código fonte usando o empacotador Rollup. Ele junta arquivos (bundling), remove código não utilizado, minifica o JS/CSS e gera uma pasta física (dist/) contendo apenas arquivos estáticos prontos para publicação na web.

- 3 npm run dev:
- Função: Executa o servidor de desenvolvimento dinâmico em tempo real na memória.
 - Quando usar: Durante a etapa de programação, para criar, testar e ver as alterações instantaneamente no navegador.
 - pm run build:
- Função: Executa a compilação final e gera os arquivos otimizados e minificados para a pasta de distribuição (/dist).
- Quando usar: Quando o projeto estiver pronto para ser publicado e hospedado em um servidor Web real (como Netlify, Vercel ou AWS).

# 3.3 Atividade 3: Arrow functions e programação assíncrona

Parte 1 - Arrow functions

- 1 : Comparação da sintaxe: Arrow fuction, usa Usa a palavra-chave function, necessita de chaves {} e da instrução explícita return para retornar valores. Sintaxe compacta com a "seta" =>. Quando o corpo tem apenas uma linha, permite o retorno implícito (dispensa as chaves {} e a palavra return).

- 3 : As Funções tradicionais criam, seu próprio contexto dinâmico de this dependendo de quem as chamou (em um evento de clique, por exemplo, o this aponta para o elemento HTML que disparou o evento). Já a Arrow Fuction Não criam seu próprio this. Elas herdam o this do escopo externo onde foram criadas (this léxico). Isso evita bugs clássicos em métodos de classes e callbacks, eliminando a necessidade de usar .bind(this)

# Questões 1:
- Reescrita da função e vantagens:
 ```js
 const animar = (tempo) => console.log("frame em", tempo);

  ```

  -  Umas das vantagens suporta hoisting que pode ser chamada no código antes da linha de declaração. Já o do Arrow Fuction, tem a sintaxe clara
  preservando o this.8

# 2:
-  Ao remover o await, o JavaScript não espera os 1200ms passarem; a variável recebe imediatamente um objeto Promise { <pending> } em vez do texto. O código segue direto para o passo seguinte sem aguardar. O await em Three.js os dados dos pixels da imagem precisam estar completamente baixados na memória antes de serem passados ao material do modelo 3D.

# O que aconteceria se tentasse usar antes?
- O motor gráfico tentaria aplicar uma textura indefinida (undefined ou nula), gerando uma malha com material preto/invisível ou travando a aplicação com erro de execução.

# 3 Comparação async/await vs. then(..):
-  Legibilidade: A versão com async/await é muito mais fácil de acompanhar porque o fluxo assíncrono é lido de forma linear ("de cima para baixo"), exatamente como código síncrono padrão.

- Impacto com múltiplos recursos encadeados: O uso de .then(...) sucessivos gera o problema conhecido como Callback Hell (ou "pirâmide de promises"), onde o código fica excessivamente aninhado para a direita, dificultando a leitura.

### 4. Apoio de IA: Uso de `loadAsync` no Three.js

* **Informe o prompt exato que você utilizou:**
> "Mostre um exemplo simples da documentação oficial do Three.js usando o método loadAsync do TextureLoader para carregar uma textura com async/await."

* **Registre a resposta gerada pela IA:**
```javascript
import * as THREE from 'three';

const carregarCenaComTextura = async () => {
  const loader = new THREE.TextureLoader();
  
 
  const textura = await loader.loadAsync('texturas/madeira.jpg');
  
  const material = new THREE.MeshBasicMaterial({ map: textura });
  const geometria = new THREE.BoxGeometry(1, 1, 1);
  const cubo = new THREE.Mesh(geometria, material);
  
  cena.add(cubo);
};
```
- o await espera o download e a decodificação completa do  arquivo de imagem pela rede antes de continuar a execução do script

# 3.4  Atividade 4
- 1 A DOM é a representação em memória da página web estruturada como uma árvore de objetos criada pelo navegador a partir do HTML. O JavaScript utiliza a DOM como uma API para acessar, modificar, criar ou remover elementos da interface.

- 2
![alt text](<Captura de tela_2026-08-18_14-53-15.png>)


# Parte 2
- 1 O requestAnimationFrame é um método do navegador criado especificamente para animações. Ele agenda a execução de uma função para o exato momento anterior ao próximo redesenho de tela. Ele tem uma sicronização com o monitor e tem uma ecnomomia de energia.



-  2
![alt text](<Captura de tela_2026-08-18_15-01-51.png>)

# Parte 3
- 1 setInterval(loop, 16) vs requestAnimationFrame(loop). A animação sofreria engasgos visuais periódicos (micro-stuttering) e eventuais rasgos de quadro (screen tearing).

- Desvantagens: O setInterval roda fora de sincronia com a taxa de varredura física do monitor. Continua rodando a todo vapor em segundo plano quando o usuário muda de aba, desperdiçando bateria e processamento sem que ninguém esteja vendo.

- 2 gl.clear(gl.COLOR_BUFFER_BIT): Envia a instrução para a GPU descartar os pixels anteriores e preencher todo o buffer de cor da tela com a cor que foi configurada no passo anterior. Three.js não desenha nada diretamente na tela por mágica; ele é uma camada de abstração de alto nível. Por baixo dos panos, o renderizador (THREE.WebGLRenderer) precisa obter esse mesmo contexto WebGL para traduzir geometrias, materiais, luzes e câmeras em instruções de baixo nível que a placa de vídeo compreenda.

