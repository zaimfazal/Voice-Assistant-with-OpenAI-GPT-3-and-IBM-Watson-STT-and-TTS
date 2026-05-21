# Voice Assistant with OpenAI GPT-3 and IBM Watson STT/TTS

A comprehensive voice-based assistant application that combines OpenAI's GPT-3 for intelligent conversation, IBM Watson's Speech-to-Text for accurate voice recognition, and Text-to-Speech for natural audio responses.

## Overview

This project creates an interactive voice assistant that listens to user input, processes it through advanced AI models, and responds with synthesized speech. It's built with a modern web interface and containerized backend services.

## Features

- 🎤 **Speech Recognition**: IBM Watson Speech-to-Text for accurate voice input processing
- 🤖 **AI Conversation**: OpenAI GPT-3 powered responses for intelligent conversation
- 🔊 **Text-to-Speech**: IBM Watson Text-to-Speech for natural audio responses
- 🌐 **Web Interface**: Interactive HTML/CSS frontend for easy interaction
- 🐳 **Containerized**: Docker support for easy deployment
- ⚡ **Real-time Processing**: Stream-based audio and text processing

## Tech Stack

- **Frontend**: JavaScript, HTML, CSS
- **Backend**: Python, JavaScript/Node.js
- **AI/ML Services**: OpenAI GPT-3, IBM Watson (STT & TTS)
- **Deployment**: Docker, Docker Compose
- **Scripting**: Shell scripts for automation

## Project Structure

```
Voice-Assistant-with-OpenAI-GPT-3-and-IBM-Watson-STT-and-TTS/
├── frontend/              # Web interface files
│   ├── index.html        # Main HTML file
│   ├── styles.css        # CSS styling
│   └── script.js         # Frontend JavaScript logic
├── backend/              # Server-side code
│   ├── app.py           # Python Flask/backend server
│   └── server.js        # JavaScript server (if applicable)
├── models/              # AI/ML Models
│   ├── stt/            # Speech-to-Text models
│   └── tts/            # Text-to-Speech models
├── docker/              # Docker configuration
│   └── Dockerfile       # Container image definition
├── scripts/             # Utility scripts
└── README.md           # This file
```

## Prerequisites

Before running this project, ensure you have:

- **API Keys**:
  - OpenAI API key for GPT-3 access
  - IBM Watson credentials (API key and service URL)
  - IBM Entitlement Key for Watson container images
- **Software**:
  - Node.js 14+ (for frontend/JavaScript components)
  - Python 3.7+ (for backend)
  - Docker & Docker Compose (for containerized deployment)
  - Git

## Installation

### Local Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/zaimfazal/Voice-Assistant-with-OpenAI-GPT-3-and-IBM-Watson-STT-and-TTS.git
   cd Voice-Assistant-with-OpenAI-GPT-3-and-IBM-Watson-STT-and-TTS
   ```

2. **Set up environment variables**:
   ```bash
   cp .env.example .env
   # Edit .env with your API credentials
   export OPENAI_API_KEY=your_openai_api_key
   export IBM_WATSON_API_KEY=your_ibm_api_key
   export IBM_WATSON_URL=your_ibm_service_url
   export IBM_ENTITLEMENT_KEY=your_ibm_entitlement_key
   ```

3. **Install dependencies**:
   ```bash
   # Backend (Python)
   pip install -r requirements.txt
   
   # Frontend (Node.js)
   npm install
   ```

4. **Run the application**:
   ```bash
   # Start backend
   python backend/app.py
   
   # In another terminal, start frontend
   npm start
   ```

### Docker Setup

1. **Login to IBM Entitled Registry**:
   ```bash
   echo $IBM_ENTITLEMENT_KEY | docker login -u cp --password-stdin cp.icr.io
   ```

2. **Build and run with Docker Compose**:
   ```bash
   docker-compose up --build
   ```

3. **Access the application**:
   Open your browser and navigate to `http://localhost:3000` (or configured port)

## Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
# OpenAI Configuration
OPENAI_API_KEY=sk-...
OPENAI_MODEL=gpt-3.5-turbo

# IBM Watson Configuration
IBM_WATSON_API_KEY=your_api_key
IBM_WATSON_URL=https://api.us-south.speech-to-text.watson.cloud.ibm.com
IBM_WATSON_AUTH_TYPE=iam
IBM_ENTITLEMENT_KEY=your_entitlement_key

# Server Configuration
PORT=3000
DEBUG=false
```

### Setting up Speech Models

For local Speech-to-Text and Text-to-Speech services, refer to the documentation in:
- `models/stt/README.md` - Speech-to-Text setup
- `models/tts/README.md` - Text-to-Speech setup

**Note**: Watson container images can take up to 10 minutes to load on the first run.

## API Integration

### OpenAI GPT-3
- Used for generating intelligent conversational responses
- Processes user queries and generates context-aware answers
- Supports streaming responses for real-time interaction

### IBM Watson Services
- **Speech-to-Text**: Converts audio input to text with support for multiple languages
- **Text-to-Speech**: Converts AI responses to natural-sounding audio
- Both services can run locally via Docker containers or connect to IBM Cloud

## Usage

1. **Start the application** using one of the installation methods above
2. **Open the web interface** in your browser
3. **Click the microphone button** to start listening
4. **Speak your question or command** clearly
5. **Receive instant AI-powered responses** in both text and audio format

## Multi-Language Support

The STT and TTS models support multiple languages. Configure supported languages in your environment or model configuration files:

- **Speech-to-Text**: English (US, UK), French, Spanish, German, and more
- **Text-to-Speech**: Multiple voices and languages available

## Deployment

### Docker Compose
```bash
docker-compose -f docker-compose.yml up
```

### Kubernetes
For production Kubernetes deployment, use the provided manifests in `k8s/` directory (if available).

### Cloud Platforms
- **Heroku**: Deploy container to Heroku
- **AWS ECS**: Container orchestration on AWS
- **Google Cloud Run**: Serverless container deployment

## Troubleshooting

### Watson Models Won't Start
- Verify IBM Entitlement Key is valid: `docker login -u cp --password-stdin cp.icr.io`
- Check Docker has sufficient memory (recommend 8GB+)
- Wait 5-10 minutes for initial image pull

### OpenAI API Errors
- Verify API key is correct and has active credits
- Check request quota and rate limits
- Review error messages in application logs

### Audio Issues
- Check microphone permissions in browser
- Verify audio input/output devices are available
- Test with sample audio files

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- [OpenAI](https://openai.com/) for GPT-3 API
- [IBM Watson](https://www.ibm.com/cloud/watson) for Speech Services
- [IBM Build Lab](https://github.com/ibm-build-lab) for Watson Speech repository and guidance
- Contributors and testers

## Support

For issues, questions, or suggestions:
- Open an [Issue](https://github.com/zaimfazal/Voice-Assistant-with-OpenAI-GPT-3-and-IBM-Watson-STT-and-TTS/issues)
- Check existing documentation in `models/` directories
- Review the Watson Speech documentation
- Contact the maintainer

## Roadmap

- [ ] Enhanced multi-language support
- [ ] User authentication and conversation history
- [ ] Advanced NLP features and context awareness
- [ ] Mobile app integration
- [ ] Real-time transcription display with speaker labels
- [ ] Custom wake-word detection
- [ ] Improved error handling and comprehensive logging
- [ ] Performance optimization and caching
- [ ] Voice command templates and shortcuts
- [ ] Integration with additional AI models

---

**Happy Coding! 🚀**
