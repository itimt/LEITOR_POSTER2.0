# Leitor OCR Otimizado com IA (Gemini & Tesseract)

Este é um aplicativo desktop desenvolvido em Python que utiliza visão computacional e inteligência artificial para capturar imagens através da webcam, extrair textos localmente (OCR) e refinar os resultados automaticamente usando o modelo de IA **Gemini 2.5 Flash**.

O projeto conta com um sistema de áudio para leitura dos textos em voz alta (Acessibilidade) e um indicador inteligente de estabilidade que avisa o momento exato em que a imagem está nítida e pronta para ser capturada, garantindo a máxima precisão no processamento.

---

## Funcionalidades

* **Feed de Vídeo em Tempo Real:** Visualização da câmera integrada diretamente na interface gráfica.
* **Indicador de Estabilidade Dinâmico:** Um sensor matemático baseado no algoritmo de *Laplaciano* analisa o frame continuamente. Mostra **ESTÁVEL** (Bolinha verde) se o texto estiver nítido e parado, ou **INSTÁVEL** (Bolinha vermelha) se houver desfoque de movimento.
* **OCR Local de Alta Performance:** Extração de texto usando a engine do Tesseract OCR de forma otimizada.
* **Refinamento com Inteligência Artificial:** Envio do texto bruto para a API do Google Gemini para corrigir erros gramaticais, palavras quebradas devido à binarização e contextualizar a leitura.
* **Leitura em Voz Alta (TTS):** Transforma o texto extraído em áudio em português (Brasil).
* **Tratamento de Imagem Inteligente:** Filtros de nitidez e contraste adaptativo (CLAHE) automáticos para garantir leitura clara mesmo em ambientes com sombras ou baixa iluminação.

---

## Pré-requisitos e Instalação

### 1. Instalação do Tesseract OCR (Obrigatório)

O motor de OCR local precisa estar instalado no seu sistema operacional:

1. Baixe o instalador do Tesseract para Windows [clicando aqui](https://www.google.com/search?q=https://github.com/UB-Mannheim/tesseract/wiki).
2. Instale no diretório padrão: `C:\Program Files\Tesseract-OCR`.
3. **Atenção:** Durante a instalação, certifique-se de marcar a caixinha de dados adicionais de script para incluir o idioma **Portuguese** (por).

### 2. Instalação das Bibliotecas do Python

Abra o seu terminal/prompt de comando na pasta do projeto e instale as dependências executando os seguintes comandos:

```bash
pip install opencv-python
pip install numpy
pip install pytesseract
pip install pyttsx3
pip install pillow
pip install google-genai

```

### 3. Configuração da API do Gemini

Abra o arquivo `main.py` e adicione a sua chave de API gerada no Google AI Studio na variável:

```python
API_KEY_GEMINI = "AIzaSyA0fcxzZICWRBVHNaTSkXh5libT0_e76oQ"

```

---

## Estrutura e Explicação do Código

O código está dividido em blocos estratégicos para garantir organização e performance:

###  Configurações Iniciais e Limpeza

* `pytesseract.tesseract_cmd`: Aponta o caminho do executável do Tesseract no Windows.
* `corrigir_texto_com_ia(texto_sujo)`: Função assíncrona que se conecta ao modelo `gemini-2.5-flash` passando instruções restritas (Prompt) para limpar erros de ortografia cometidos pelo OCR de forma invisível ao usuário.
* `limpar_texto(texto)`: Filtro local que remove linhas vazias, caracteres especiais fantasmas (ruídos de fundo) e analisa se a linha possui mais de 65% de "sujeira", descartando-a antes de enviar para a IA.

###  Visão Computacional e Estabilidade

* `verificar_estabilidade(frame)`: Executa a operação matemática `cv2.Laplacian` na imagem convertida em tons de cinza. Ela mede a variação focal (bordas nítidas). Se o valor passar do limiar de segurança (70), o sistema valida que o usuário não está tremendo a câmera e que o texto está focado.
* `melhorar_imagem(img)`: Aplica um filtro adaptativo chamado CLAHE (Contrast Limited Adaptive Histogram Equalization). Diferente da binarização tradicional em preto-e-branco puro (que borra letras pequenas), o CLAHE clareia o fundo e escurece as letras preservando os contornos reais delas.

###  Interface Gráfica (Tkinter) e Loops

* `update_video()`: Roda em um loop contínuo de alta performance (atualizando a cada 10ms), garantindo que o vídeo exiba a imagem a **60 FPS** constantes. Ele também renderiza textualmente os status "ESTÁVEL" ou "INSTÁVEL".
* `processar_frame()` & `async_refinar_ia()`: São despachados em *threads* em segundo plano (`threading.Thread`). Isso impede que a tela do programa congele ("Não respondendo") enquanto a imagem é processada e a API da IA é consultada.

---

##  Como Usar o Sistema

1. Execute o arquivo principal:
```bash
python main.py

```


2. **Posicione o texto** na frente da sua câmera/webcam.
3. Olhe para o visor e certifique-se de que o indicador no topo mudou para **`● ESTÁVEL` (Verde)**.
4. Pressione a **Barra de Espaço** no seu teclado ou clique no botão **Capturar**.
5. O texto processado aparecerá na caixa inferior. Em poucos segundos, a IA completará o refinamento deixando o texto limpo.
6. Clique em **Ler em voz alta** para ouvir o texto extraído.
7. Se quiser resetar a tela para uma nova leitura, basta clicar em **Limpar**.

---

##  Atalhos do Teclado

* `[Barra de Espaço]`: Captura a imagem instantaneamente (funciona apenas quando o status estiver **ESTÁVEL**).

---

## Comandos Úteis de Manutenção (Terminal)

Caso precise gerenciar ou testar o ambiente do projeto no futuro:

* **Verificar câmeras conectadas no computador:**
Se seu sistema possuir mais de uma câmera, clique no botão **"Trocar câmera"** na interface para alternar dinamicamente os índices (`0`, `1`, `2`, etc).
* **Testar se o Tesseract está no Path do Windows:**
```bash
tesseract --version