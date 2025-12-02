🗣️ Assistente Virtual com PLN
Este projeto implementa um assistente virtual em Python que utiliza Processamento de Linguagem Natural (PLN) para interpretar comandos de voz e executar ações automatizadas.
O sistema integra Speech-to-Text (STT), Text-to-Speech (TTS) e um módulo de execução de comandos inteligentes.

🚀 Funcionalidades
- 🎤 Reconhecimento de fala (STT): converte voz em texto usando speech_recognition.
- 🔊 Síntese de fala (TTS): transforma texto em áudio com pyttsx3.
- ⚡ Execução de comandos: abre Wikipedia, YouTube ou localiza farmácias próximas.
- 🧠 PLN com spaCy: interpreta frases naturais para identificar intenções e entidades.

📦 Requisitos
- Python 3.8+
- Bibliotecas:
- speechrecognition
- pyttsx3
- spacy
- pyaudio (para captura de áudio)
- webbrowser
Instale as dependências:
pip install speechrecognition pyttsx3 spacy pyaudio
python -m spacy download pt_core_news_sm

▶️ Como usar
- Clone este repositório:
git clone https://github.com/seuusuario/assistente-virtual-pln.git

- Execute o programa:
python assistente.py

- Fale comandos como:
- “Quero assistir vídeos de música no YouTube”
- “Me fale sobre Albert Einstein na Wikipedia”
- “Preciso de uma farmácia agora”

📂 Estrutura do Projeto
assistente-virtual-pln/
│── assistente.py        # Código principal
│── README.md            # Documentação

🛠️ Exemplos de Expansão
- Adicionar novos comandos (Spotify, WhatsApp Web, previsão do tempo).
- Treinar um classificador de intenções com NLTK ou scikit-learn.
- Integrar APIs externas (Google Maps, OpenWeather).

🤝 Contribuição
Contribuições são bem-vindas! Para colaborar:
- Faça um fork do projeto.
- Crie uma branch para sua modificação:
git checkout -b minha-feature
- Realize suas alterações e faça commit:
git commit -m "Adiciona nova funcionalidade X"
- Envie para sua branch:
git push origin minha-feature
- Abra um Pull Request descrevendo suas mudanças.
Se encontrar problemas ou tiver sugestões, abra uma issue para discussão.

👨‍💻 Autor
Projeto desenvolvido por Bruno, como parte de estudos em PLN e Assistentes Virtuais.
