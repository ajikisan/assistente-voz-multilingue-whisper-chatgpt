# 🎙️ Assistente de Voz Multi-Idiomas com Whisper e ChatGPT

## 📌 Descrição do Projeto

Este projeto foi desenvolvido como parte de um **Desafio da Digital Innovation One (DIO)** e tem como objetivo replicar um **assistente de voz multi-idiomas**, utilizando:

* **Whisper** para transcrição de áudio
* **ChatGPT (API OpenAI)** para geração de respostas em texto
* **Google Colab** como ambiente de execução

O fluxo principal consiste em:

1. Upload de um arquivo de áudio
2. Transcrição automática do áudio
3. Envio do texto transcrito para um modelo de linguagem
4. Retorno de uma resposta textual gerada pela IA
5. Síntese da resposta textual gerada pela IA reproduzida em voz

---

## 🧠 Arquitetura da Solução

```
Áudio (Upload)
   ↓
Whisper (Speech-to-Text)
   ↓
Texto transcrito
   ↓
ChatGPT (Text Generation)
   ↓
Resposta em texto
   ↓
Síntese da resposta em voz
```

---

## 🛠️ Tecnologias Utilizadas

* Python 3.10+
* Google Colab
* OpenAI API
* Whisper
* ChatGPT (modelo GPT)

---

## 📦 Dependências e Importações

Esta seção descreve as principais bibliotecas utilizadas no projeto e o papel de cada uma dentro da solução.

---

### 🔹 `google.colab`

Biblioteca específica do ambiente **Google Colab**, utilizada para facilitar a interação com o notebook, incluindo:

* Upload de arquivos de áudio pelo usuário
* Acesso seguro a variáveis sensíveis (API Keys) por meio de *Secrets*

```python
from google.colab import files, userdata
```

---

### 🔹 `openai`

Biblioteca oficial para comunicação com a **API da OpenAI**, responsável por:

* Enviar o texto transcrito ao modelo de linguagem
* Receber a resposta gerada pelo ChatGPT

```python
from openai import OpenAI
```

---

### 🔹 `whisper`

Biblioteca de **Speech-to-Text**, utilizada para:

* Transcrever arquivos de áudio em diferentes idiomas
* Converter fala em texto para posterior processamento pelo modelo de linguagem

```python
import whisper
```

---

### 🔹 `gtts`

Biblioteca **Google Text-to-Speech**, responsável por:

* Converter texto em áudio
* Gerar respostas faladas no idioma português

```python
from gtts import gTTS
```

---

### 🔹 `IPython.display`

Utilizada para melhorar a experiência interativa no notebook, permitindo:

* Reprodução automática de áudios diretamente no Google Colab

```python
from IPython.display import Audio
```

---

### 🔹 `os`

Biblioteca padrão do Python, utilizada para:

* Gerenciamento de variáveis de ambiente
* Manipulação de caminhos e arquivos no sistema

```python
import os
```

---

As dependências do projeto estão listadas no arquivo `requirements.txt`, permitindo a reprodução do ambiente localmente.

Para instalar:

```bash
pip install -r requirements.txt
```

> ℹ️ No Google Colab, algumas bibliotecas já vêm pré-instaladas.

---

## 🔐 Gerenciamento de Chaves de API

A chave da OpenAI é carregada de forma segura através do **Secrets do Google Colab**, evitando exposição no código-fonte:

```python
from google.colab import userdata
api_key = userdata.get('Whisper')
```

A inicialização do cliente é feita utilizando essa chave:

```python
from openai import OpenAI
client = OpenAI(api_key=api_key)
```

---

## ⚠️ Limitação Técnica Importante

Durante a execução do projeto, foi identificado o seguinte erro:

```
RateLimitError (429) - insufficient_quota
```

### 🔎 Explicação

Apesar da **chave de API estar corretamente configurada e carregada**, a conta utilizada **não possui créditos ativos ou atingiu o limite de uso permitido pela OpenAI**.

Esse erro não está relacionado a falhas no código, mas sim a uma restrição de uso da API, que exige:

* Plano ativo com billing habilitado, ou
* Créditos disponíveis na conta

### 🧩 Impacto no Projeto

* A transcrição com Whisper pode funcionar normalmente
* A geração de respostas pelo ChatGPT fica bloqueada
* O fluxo conceitual do assistente permanece válido

Essa limitação é comum em ambientes educacionais e não compromete a proposta técnica do desafio.

---

## ✅ Possíveis Alternativas

* Ativar billing na conta OpenAI (com limite mensal reduzido)
* Utilizar respostas simuladas (mock) para fins educacionais
* Integrar com outros modelos open-source (ex: Hugging Face)

---

## 🔊 Síntese de Voz (Text-to-Speech)

Após a geração da resposta textual pelo modelo de linguagem, o projeto realiza a **conversão do texto em áudio**, permitindo que o assistente responda por voz.

### 🧪 Conversão para áudio no formato WAV

Nesta etapa, é utilizada a biblioteca **gTTS (Google Text-to-Speech)** para transformar o texto retornado pelo ChatGPT em áudio no idioma português. O arquivo é salvo no formato **WAV** e reproduzido automaticamente no Google Colab.

```python
from gtts import gTTS

gtts_object = gTTS(text=chatgpt_response, lang='pt', slow=False)
response_audio = "/content/response_audio.wav"
gtts_object.save(response_audio)

display(Audio(response_audio, autoplay=True))
```

O formato WAV foi escolhido por sua simplicidade e ampla compatibilidade com processamento de áudio.

---

### 🧪 Conversão alternativa para áudio no formato MP3

Como abordagem complementar, o projeto também demonstra a geração do áudio no formato **MP3**, mais compacto e adequado para compartilhamento externo.

```python
from IPython.display import Audio

tts = gTTS(text=chatgpt_response, lang="pt")
tts.save("resp_chatgpt_voz.mp3")

Audio("resp_chatgpt_voz.mp3", autoplay=True)
```

As duas abordagens foram mantidas intencionalmente no notebook com **finalidade didática**, evidenciando a flexibilidade da biblioteca gTTS e a possibilidade de escolher diferentes formatos de saída de áudio.

---

## 📚 Aprendizados

* Uso seguro de chaves de API no Google Colab
* Integração de Speech-to-Text com modelos de linguagem
* Conversão de texto em áudio (Text-to-Speech)
* Tratamento e entendimento de erros de quota da OpenAI
* Importância de documentar limitações técnicas

---

## 👩‍🎓 Autoria - Mirian Ajiki Molicawa

Projeto desenvolvido para fins educacionais no contexto do bootcamp da **Digital Innovation One (DIO)**.

---

> 💡 *Mesmo com limitações de quota, o projeto demonstra corretamente a arquitetura e integração entre Whisper e ChatGPT.*
