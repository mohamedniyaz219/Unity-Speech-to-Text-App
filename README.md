# STT1 - Unity Speech-to-Text Project

A Unity project demonstrating speech-to-text functionality using OpenAI's Whisper API integration.

## 📋 Project Overview

This Unity application provides real-time speech-to-text conversion using OpenAI's Whisper model. The project allows users to record audio through their microphone and convert it to text using artificial intelligence.

## 🔧 Technical Specifications

- **Unity Version**: 2022.3.58f1 LTS
- **Target Framework**: .NET Standard 2.1
- **Platform Support**: Windows, macOS, Linux (WebGL has microphone limitations)
- **Dependencies**: OpenAI Unity Package

## 📦 Dependencies

This project uses the following packages:

- **OpenAI Unity**: `com.srcnalt.openai-unity` - For OpenAI API integration
- **Unity UI**: Built-in UI system for interface elements
- **Unity Timeline**: For animation and sequencing
- **TextMeshPro**: For enhanced text rendering

## 🚀 Getting Started

### Prerequisites

1. **Unity Hub** and **Unity 2022.3.58f1 LTS** or compatible version
2. **Git** for version control
3. **OpenAI API Key** - You'll need an account at [OpenAI](https://openai.com/)

### Installation

1. **Clone the repository**:
   ```bash
   git clone <your-repository-url>
   cd STT1
   ```

2. **Open in Unity**:
   - Launch Unity Hub
   - Click "Add" and select the project folder
   - Open the project in Unity 2022.3.58f1 LTS

3. **Configure OpenAI API**:
   - Obtain your API key from OpenAI
   - The project is currently configured to fetch the API key from a Google Drive link
   - For security, consider updating the `Whisper.cs` script to use environment variables or Unity's secure storage

## 🎮 Usage

### Basic Operation

1. **Launch the Application**:
   - Open the `SampleScene` in the `Assets/Scenes/` folder
   - Press Play in the Unity Editor

2. **Recording Audio**:
   - Select your preferred microphone from the dropdown menu
   - Click the "Record" button to start recording
   - The system will record for the specified duration (default: 5 seconds)
   - Audio will be automatically processed and converted to text

3. **View Results**:
   - Transcribed text will appear in the message UI element
   - Progress bar shows the processing status

### Microphone Selection

- The dropdown menu lists all available microphone devices
- Your selection is automatically saved for future sessions
- Note: WebGL builds have limited microphone support

## 📁 Project Structure

```
STT1/
├── Assets/
│   ├── Samples/
│   │   └── OpenAI Unity/
│   │       └── 0.2.2/
│   │           └── Whisper/
│   │               ├── Whisper.cs          # Main STT logic
│   │               └── SaveWav.cs          # Audio file utilities
│   └── Scenes/
│       └── SampleScene.unity               # Main scene
├── Packages/
│   ├── manifest.json                       # Package dependencies
│   └── packages-lock.json                  # Package versions lock
├── ProjectSettings/                        # Unity project settings
├── .gitignore                             # Git ignore rules
└── README.md                              # This file
```

## 🔧 Configuration

### Audio Settings

- **Recording Duration**: Default 5 seconds (configurable in `Whisper.cs`)
- **Output Format**: WAV format for OpenAI API compatibility
- **Sample Rate**: Determined by microphone specifications

### API Configuration

The project uses OpenAI's Whisper API for speech recognition. Current configuration:
- Model: Whisper (latest available)
- Language: Auto-detect
- Audio format: WAV

## 🛠️ Development

### Key Scripts

1. **`Whisper.cs`**: Main component handling:
   - Microphone input management
   - Audio recording and processing
   - OpenAI API communication
   - UI updates and user feedback

2. **`SaveWav.cs`**: Utility class for:
   - Converting Unity AudioClip to WAV format
   - File I/O operations for audio data

### Extending the Project

To add new features:

1. **Multiple Languages**: Modify the Whisper API call to specify target languages
2. **Real-time Processing**: Implement streaming audio processing
3. **Custom Models**: Integrate other speech recognition services
4. **Audio Effects**: Add noise reduction or audio enhancement

## ⚠️ Important Notes

### Security

- **API Key Management**: The current implementation fetches the API key from an external URL
- **Recommendation**: Implement secure API key storage for production use
- **Never commit API keys** to version control

### Platform Limitations

- **WebGL**: Microphone access is limited in web browsers
- **Mobile**: Additional permissions may be required for microphone access
- **Performance**: Real-time processing requires adequate system resources

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Resources

- [Unity Documentation](https://docs.unity3d.com/)
- [OpenAI API Documentation](https://platform.openai.com/docs/)
- [OpenAI Unity Package](https://github.com/srcnalt/OpenAI-Unity)
- [Whisper API Reference](https://platform.openai.com/docs/guides/speech-to-text)

## 📧 Support

For questions and support:
- Open an issue in this repository
- Check the [Unity Forums](https://forum.unity.com/)
- Review [OpenAI Community](https://community.openai.com/)

---

**Note**: This project is for educational and development purposes. Ensure you comply with OpenAI's usage policies and terms of service when using their API.