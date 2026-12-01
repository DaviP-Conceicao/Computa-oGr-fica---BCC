# Introdução ao Three.js – Parte II
## Roteiro de Atividades

- **Aluno:** Davi Paulino Conceição
- **Data:** 24/08/2026

---

### Atividade 3: Render loop com animação dependente do tempo

#### 2. Questões Teóricas e Apoio de IA

**(a) Abordagem ingênua vs. Animação dependente do tempo**

* **Prompt utilizado:**
  > "Por que incrementar a rotação de um objeto por um valor fixo (ex: rotation.x += 0.01) a cada quadro é considerado uma abordagem ingênua em Three.js e qual é a forma correta?"
* **Resposta gerada pela IA:**
  > "Essa abordagem é ingênua porque a velocidade da animação fica atrelada à taxa de quadros (*frame-rate*) do monitor do usuário. Em um monitor de 60Hz (60 FPS), o cubo rotacionará 0.6 radianos por segundo. Em um monitor gamer de 144Hz ou 240Hz, o cubo girará mais que o dobro da velocidade. Além disso, se o computador sofrer uma queda de desempenho (lag), a rotação parecerá em câmera lenta. A forma correta é usar **animação baseada em delta time ($\Delta t$)**, multiplicando a velocidade angular pelo tempo transcorrido entre o quadro anterior e o atual (`velocidade * delta`)."
* **resposta:**
  > É ingênua porque computadores diferentes rodam em taxas de quadros diferentes (60Hz, 144Hz, quedas de FPS). Quem tem tela de 144Hz vê o cubo girar muito mais rápido do que quem tem tela de 60Hz. A forma correta é multiplicar a velocidade pelo tempo decorrido entre os quadros (`delta`), garantindo que o cubo gire na mesma velocidade física em qualquer computador.

**(b) Papel da função `requestAnimationFrame()`**

* **Prompt utilizado:**
  > "Qual é o papel da função requestAnimationFrame no navegador e qual sua relação com a função de animação em Three.js?"
* **Resposta gerada pela IA:**
  > "A função `requestAnimationFrame(callback)` solicita ao navegador que execute uma função específica antes da próxima atualização de tela (*repaint*). Ela sincroniza a renderização com a taxa de atualização física do monitor (*V-Sync*), evita cortes na imagem (*screen tearing*) e pausa a execução automaticamente quando a aba fica em segundo plano ou minimizada, economizando bateria e recursos de CPU/GPU."
* **Minha resposta:**
  > O `requestAnimationFrame` avisa o navegador para rodar o próximo quadro de animação sincronizado com a taxa de atualização da tela. Ele é muito mais eficiente que um `setInterval` porque não trava a CPU e pausa sozinho se o usuário mudar de aba.

---

#### 3. Teste de Desempenho com `simulaProcessamento(ms)` (Incremento Fixo `0.01`)

| Atraso Simulado (`ms`) | FPS Registrado | Impressão Visual da Rotação |
| :--- | :--- | :--- |
| **0 ms (Sem atraso)** | ~60.00 FPS | Giro fluido e contínuo. |
| **10 ms** | ~40.00 FPS | O cubo começa a girar visivelmente mais devagar. |
| **20 ms** | ~25.00 FPS | Rotação em câmera lenta. |
| **50 ms** | ~15.00 FPS | Rotação extremamente lenta e com travamentos evidentes. |

* **Conclusão do teste:** Como a rotação dependia apenas da passagem de quadros fixos (`+ 0.01`), a queda de FPS fez o objeto perder velocidade no mundo real.

---

#### 4. Refatoração com Delta Time (`THREE.Clock`)

* **Código implementado:**
```javascript
const clock = new THREE.Clock();
const velocidadeAngular = 1.0; 

function animate() {
  requestAnimationFrame(animate);

  const delta = clock.getDelta(); 

  cube.rotation.x += velocidadeAngular * delta;
  cube.rotation.y += velocidadeAngular * delta;

  renderer.render(scene, camera);
}
animate();