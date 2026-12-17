# JARVIS OS for Raspberry Pi 4 (1GB)

![JARVIS UI v1.2 Final](https://static.prod-images.emergentagent.com/jobs/dee58d7c-0e71-41eb-8504-da3cf215ea84/images/2c4ed96bc4bbcffc7a7f7d4dfeb7da5d3831a6e35321c59c468f15f8be701b70.png)

A lightweight, Stark Industries-inspired AI terminal OS shell.

## Quick Start

```bash
git clone https://github.com/jitheshsamuel-tomatensalot/JARVIS-RaspberryPi.git
cd JARVIS-RaspberryPi
chmod +x setup.sh
sudo ./setup.sh
```

Then open `jarvis_core.py` and put your Groq API key in `GROQ_API_KEY`.

## Components
- **jarvis_os.py**: Full-screen UI (clock, Arc Reactor, WiFi and audio status).
- **jarvis_core.py**: Brain (Groq Llama 3), offline Vosk wake word ("Jarvis"), Piper voice.
- **setup.sh**: Installs everything and boots into the UI.
