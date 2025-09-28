# Universal AI Aimbot

**Este projeto está passando por uma modernização para se transformar de um script Python em uma aplicação de desktop completa.**

---

## 🚀 Modernização do Projeto: Rumo a uma Aplicação Desktop

O script original foi um excelente protótipo. A próxima fase deste projeto é evoluí-lo para uma aplicação de desktop robusta e amigável com uma interface gráfica (GUI).

### Melhorias Planejadas:

*   **Interface Gráfica (GUI):** Estamos construindo uma UI moderna com **CustomTkinter** que permitirá aos usuários:
    *   Iniciar e parar o aimbot com um clique.
    *   Ajustar configurações como `suavidade` e `offset da cabeça` em tempo real com sliders e campos de entrada.
    *   Ver o feed de vídeo ao vivo diretamente na janela da aplicação.
    *   Receber atualizações de status claras.
*   **Modelo de IA Atualizado:** Vamos atualizar do YOLOv5 para o **YOLOv8**, que oferece melhor desempenho e precisão.
*   **Configuração Externa:** Todas as configurações serão movidas para um arquivo `config.json`, facilitando a personalização e o compartilhamento de configurações sem tocar no código.
*   **Código Reestruturado:** O projeto será refatorado para uma arquitetura limpa e baseada em classes, tornando-o mais fácil de manter e expandir.
*   **Executável Independente:** A aplicação final será empacotada em um único arquivo `.exe` com o **PyInstaller**, para que não seja necessária a instalação do Python para executá-la.

### Nova Estrutura do Projeto:

```
/AI-Aimbot-Desktop
├── /app
│   ├── main.py
│   ├── ui.py
│   ├── aimbot.py
│   ├── detection.py
│   ├── screen_capture.py
│   └── config.py
├── /assets
│   └── icon.png
├── config.json
└── requirements.txt
```

---

## Versão Original do Script (Legado)

Abaixo está a documentação para o script Python original.

### Vídeo de demonstração: [https://streamable.com/z8hv7h](https://streamable.com/z8hv7h)

> **Aviso:**
> Este projeto destina-se apenas a fins educacionais e experimentais. O autor não se responsabiliza por qualquer uso indevido. Use esta ferramenta por sua conta e risco e certifique-se de cumprir todas as leis aplicáveis e os termos de serviço dos jogos.

---

### Visão Geral

Este projeto implementa um aimbot que detecta automaticamente alvos na tela e move o ponteiro do mouse suavemente para travar neles. Construído com Python, ele aproveita o poder de um modelo YOLOv5 pré-treinado para detecção de objetos em tempo real e utiliza a captura de tela via `dxcam`. O aimbot é ativado com o botão direito do mouse e fornece feedback visual (caixas delimitadoras, FPS e informações do alvo) em uma janela do OpenCV.

O código foi desenvolvido por **Fabio Silva**, como um projeto pessoal. Ele serve como uma ferramenta de aprendizado para visão computacional e processamento em tempo real.

---

### Funcionalidades

- **Detecção de Objetos em Tempo Real:**
  Utiliza um modelo YOLOv5 pré-treinado (carregado via `torch.hub`) para detectar objetos em uma região definida da tela.

- **Captura de Tela:**
  Usa `dxcam` para capturar uma região específica da sua tela para processamento.

- **Movimento Suave do Mouse:**
  Calcula e aplica movimentos de mouse suaves e graduais para simular a funcionalidade de aimbot com suavidade e offset da cabeça configuráveis.

- **Travamento de Alvo:**
  Seleciona e trava automaticamente no alvo mais próximo do centro da tela. Ele também mantém o rastreamento do alvo verificando a proximidade entre os frames.

- **Controle de Ativação:**
  Ativa ou desativa o aimbot usando o botão direito do mouse.

- **Feedback Visual na Tela:**
  Exibe caixas delimitadoras, pontuações de confiança, FPS e status do aimbot em uma janela.

---

### Instalação (Script Legado)

### Pré-requisitos

- **Sistema Operacional:** Windows (o projeto usa bibliotecas específicas do Windows como `win32api` e `dxcam`)
- **Python:** Versão 3.8 ou superior é recomendada

### Bibliotecas Python Necessárias

Instale as dependências necessárias via `pip`. Você pode criar um ambiente virtual se desejar.

```bash
pip install opencv-python torch numpy dxcam pynput pywin32
```

> **Nota:**
> O projeto usa o modelo YOLOv5 da Ultralytics, que será baixado automaticamente ao executar o código pela primeira vez.

---

### Uso (Script Legado)

1.  **Clone o Repositório:**

2.  **Execute o Programa:**

   Simplesmente execute o arquivo Python principal:

   ```bash
   python script.py
   ```

3.  **Controles:**

   - **Botão Direito do Mouse:** Segure para ativar o aimbot; solte para desativar.
   - **Tecla 'q':** Pressione para sair da aplicação.