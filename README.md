# Conversão em Lote de PDF para JPG com Python

Este projeto oferece uma solução automatizada para converter múltiplos arquivos PDF em imagens JPG. O script foi desenvolvido para processamento em lote (*bulk conversion*), ideal para digitalização de documentos, preparação de datasets para OCR ou arquivamento digital.

### 📋 Contexto e Objetivo
Processar grandes volumes de documentos PDF manualmente é inviável. Este notebook resolve o problema utilizando a biblioteca `pdf2image`, que atua como uma interface para a ferramenta `Poppler`, permitindo a extração de páginas de PDFs e sua conversão direta para formatos de imagem com alta qualidade.

### ⚙️ Funcionalidades
* **Conversão em Lote:** Processa todos os PDFs de um diretório de entrada.
* **Qualidade Preservada:** Gera imagens nítidas adequadas para leitura ou processamento posterior.
* **Organização Automática:** Salva os arquivos convertidos em um diretório de saída estruturado.

### 🛠️ Pré-requisitos
Para executar este projeto, você precisa de duas dependências principais:

1.  **Bibliotecas Python:** Listadas em `requirements.txt`.
2.  **Poppler (Dependência de Sistema):** * O `pdf2image` requer o `Poppler` instalado no sistema operacional (não é instalado via pip).
    * **Windows:** Baixe o binário do Poppler e adicione a pasta `/bin` às Variáveis de Ambiente (PATH).
    * **Linux:** `sudo apt-get install poppler-utils`
    * **Mac:** `brew install poppler`

### 🚀 Como Executar

1.  **Instale as dependências:**
    ```bash
    pip install -r requirements.txt
    ```

2.  **Prepare as pastas:**
    * Crie uma pasta para os arquivos de origem (ex: `input_folder`).
    * Crie uma pasta para os arquivos de destino (ex: `output_folder`).

3.  **Execute o Notebook:**
    * Abra o arquivo `.ipynb`.
    * Defina os caminhos das pastas de entrada e saída nas células de configuração.
    * Execute o script para processar os arquivos.

---
*Nota: Este projeto foi configurado para execução local. Se for rodar em ambientes como Kaggle ou Google Colab, pode ser necessário instalar o `poppler-utils` via comando de sistema no início do notebook.*