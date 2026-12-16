# ⚔️ MALENIA // BLADE OF MIQUELLA — Real-Time ASCII Shader & Telemetry Pipeline

> *"I am Malenia. Blade of Miquella. And I have never known defeat."*

Uma interface web de alta tecnologia inspirada na estética **Dark Fantasy (Elden Ring — Unalloyed Gold & Scarlet Rot)** combinada com consoles científicos de engenharia de baixo nível. O projeto integra um viewport de renderização ASCII camuflado (`mln.mp4`) sincronizado em tempo real com um terminal de telemetria matricial e métricas de processamento.

🔗 **Live Demo (GitHub Pages):** `https://binootto.github.io/MaleniaASCII/`

---

## ✨ Principais Recursos

* **Viewport de Renderização Camuflado (`mln.mp4`):**
  * Integração perfeita ao fundo abissal (`#070608`) utilizando composição óptica (`mix-blend-mode: lighten`), cantoneiras de mira técnica em dourado metálico (`#d4af37`) e camada de *scanlines* CRT alternável.
  * Indicador de status ao vivo (`[ LIVE STREAM // 60.0 FPS // BUFFER: LOCKED ]`) com pulso luminoso em vermelho *Scarlet Rot* (`#e63946`).
* **Console de Telemetria Sincronizado em Tempo Real:**
  * Acompanha o ciclo de reprodução do vídeo (`video.currentTime` via `requestAnimationFrame`), exibindo logs contínuos de alocação de memória (`Uint8Array`), transformações perceptuais **CIE $L^*a^*b^*$**, convolução direcional de **Sobel $3\times3$**, difusão de erro de **Floyd-Steinberg** e rasterização de glifos.
  * Pausar ou reiniciar o vídeo congela ou reseta instantaneamente o fluxo de execução do terminal.
* **Zero Vazamento de Memória (DOM Circular Ring Buffer):**
  * O console recicla um buffer circular fixo de 32 nós no DOM, garantindo execução contínua a 60+ FPS sem acúmulo de elementos HTML ou sobrecarga de RAM.
* **HUD de Métricas Dinâmicas & Controles Táteis:**
  * Monitoramento ao vivo de **Frame Exato**, **Timestamp**, **Carga de GPU/Worker**, **Entropia de Caracteres (`bits/px`)**, **Densidade de Glifos** e barra de varredura de memória.
  * Controles interativos para pausar/retomar o stream, alternar o filtro CRT e resetar o buffer.

---

## 🧮 Fundamentos Matemáticos Representados no Pipeline

A telemetria do sistema modela as etapas clássicas de conversão de imagem/vídeo para arte ASCII de alta fidelidade:

1. **Luminância Perceptual (CIE 1976 $L^*a^*b^*$):**
   Conversão de canais sRGB não-lineares para luz linear e extração da luminosidade perceptual $L^*$, preservando o contraste fino das sombras metálicas da armadura e dos tons escarlates.
2. **Detecção de Bordas por Convolução de Sobel ($G_x, G_y$):**
   Cálculo da magnitude do gradiente $\|G\| = \sqrt{G_x^2 + G_y^2}$ e orientação angular $\theta = \operatorname{atan2}(G_y, G_x)$ para seleção de glifos direcionais (`/`, `\`, `|`, `-`) nos contornos da lâmina e das asas do elmo.
3. **Difusão de Erro de Floyd-Steinberg:**
   Distribuição matricial do erro residual de quantização entre pixels vizinhos utilizando os pesos $[7/16,\; 3/16,\; 5/16,\; 1/16]$ para gerar meio-tons orgânicos.

---

## 📂 Estrutura do Repositório

```text
MaleniaASCII/
├── index.html   # Aplicação autocontida (HTML5, CSS3 temático e Engine de Telemetria JS)
├── mln.mp4      # Stream de vídeo pré-renderizado da animação ASCII da Malenia
└── README.md    # Documentação do projeto
```

---

## 🚀 Como Executar Localmente ou Publicar

### Execução Local
Como o navegador aplica políticas de segurança para mídia local, utilize um servidor HTTP simples na raiz do projeto:

```bash
# Usando Python 3
python -m http.server 8080

# Ou usando Node.js (npx)
npx serve .
```
Acesse `http://localhost:8080` no navegador. *(Caso `mln.mp4` não seja encontrado automaticamente, a interface oferece um botão integrado para selecionar o arquivo de vídeo direto do computador).*

### Deploy no GitHub Pages
1. Certifique-se de que `index.html` e `mln.mp4` estejam na raiz da branch `main`.
2. Acesse **Settings → Pages** no repositório.
3. Selecione **Deploy from a branch** → Branch `main` / `/ (root)` e clique em **Save**.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5 & CSS3 Moderno:** CSS Grid, variáveis customizadas, funções fluidas (`clamp()`), composição visual (`mix-blend-mode`) e tipografia monoespaçada (`JetBrains Mono` & `Fira Code`).
* **JavaScript (ES6+ Vanilla):** Loop de sincronização via `requestAnimationFrame`, manipulação de mídia HTML5 e gerenciamento de buffer circular no DOM sem dependências externas.