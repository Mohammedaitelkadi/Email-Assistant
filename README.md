# 📧 Email Assistant - AI-Powered Email Reply Generator

<div align="center">

![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.7-brightgreen?style=for-the-badge&logo=spring)
![React](https://img.shields.io/badge/React-19.1.1-blue?style=for-the-badge&logo=react)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI-yellow?style=for-the-badge&logo=google)

**An intelligent, full-stack email assistant application that leverages Google Gemini AI to generate professional email replies instantly. Available as a web application and browser extension for seamless Gmail integration.**

[Features](#-features) • [Architecture](#-architecture) • [Installation](#-installation) • [Usage](#-usage) • [API Documentation](#-api-documentation)

</div>

---

## ✨ Features

- 🤖 **AI-Powered Generation**: Utilizes Google Gemini AI to generate contextually appropriate email replies
- 🎨 **Customizable Tone**: Choose from professional, casual, or friendly tones for your email responses
- 🌐 **Web Application**: Beautiful, responsive React-based web interface with Material-UI components
- 🔌 **Browser Extension**: Seamless Gmail integration with one-click AI reply generation
- ⚡ **Reactive Backend**: High-performance Spring Boot backend with WebFlux for non-blocking operations
- 📋 **Copy to Clipboard**: Easy one-click copying of generated replies
- 🔄 **Real-time Processing**: Fast, asynchronous email generation with loading indicators

---

## 🏗️ Architecture

This project consists of three main components:

### 1. **Backend Service** (`email-writer-sb`)
- **Framework**: Spring Boot 3.5.7
- **Language**: Java 17
- **Key Technologies**: 
  - Spring WebFlux for reactive HTTP client operations
  - WebClient for API communication with Google Gemini
  - Jackson for JSON processing
  - Lombok for reduced boilerplate code

### 2. **Frontend Application** (`email-writer-react`)
- **Framework**: React 19.1.1
- **Build Tool**: Vite 7.1.7
- **UI Library**: Material-UI (MUI) 7.3.5
- **HTTP Client**: Axios 1.13.2

### 3. **Browser Extension** (`email-writer-exte`)
- **Type**: Chrome Extension (Manifest V3)
- **Integration**: Gmail.com
- **Features**: 
  - Automatic email content extraction
  - Injected "AI Reply" button in Gmail compose window
  - Direct reply insertion into compose box

---

## 🛠️ Tech Stack

### Backend
- **Spring Boot** 3.5.7
- **Java** 17
- **Spring WebFlux** - Reactive web framework
- **Lombok** - Annotation-based code generation
- **Jackson** - JSON processing
- **Maven** - Dependency management

### Frontend
- **React** 19.1.1
- **Vite** 7.1.7
- **Material-UI** 7.3.5
- **Axios** 1.13.2
- **Emotion** - CSS-in-JS styling

### Browser Extension
- **Manifest V3** - Chrome extension standard
- **Vanilla JavaScript** - Content script implementation
- **DOM Mutation Observer** - Dynamic UI detection

### AI Integration
- **Google Gemini API** - AI model for email generation

---

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Java Development Kit (JDK)** 17 or higher
- **Maven** 3.6+ (or use the included Maven wrapper)
- **Node.js** 16+ and **npm** (or **yarn**)
- **Google Gemini API Key** ([Get one here](https://makersuite.google.com/app/apikey))
- **Chrome Browser** (for extension testing)

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd emailAssistant
```

### 2. Backend Setup (`email-writer-sb`)

#### Step 1: Navigate to backend directory
```bash
cd email-writer-sb
```

#### Step 2: Configure Environment Variables

Create a `.env` file or set environment variables:

```bash
export GEMINI_URL="https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key="
export GEMINI_KEY="your-gemini-api-key-here"
```

Alternatively, update `src/main/resources/application.properties`:

```properties
spring.application.name=email-writer-sb
gemini.api.url=https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=
gemini.api.key=your-gemini-api-key-here
```

**Note**: The current implementation has hardcoded values in `EmailGeneratorService.java`. You should uncomment the `@Value` annotations and use the properties file for production.

#### Step 3: Build and Run

Using Maven Wrapper (Windows):
```bash
.\mvnw.cmd clean install
.\mvnw.cmd spring-boot:run
```

Using Maven Wrapper (Linux/Mac):
```bash
./mvnw clean install
./mvnw spring-boot:run
```

Or using Maven directly:
```bash
mvn clean install
mvn spring-boot:run
```

The backend will start on `http://localhost:8080`

### 3. Frontend Setup (`email-writer-react`)

#### Step 1: Navigate to frontend directory
```bash
cd email-writer-react
```

#### Step 2: Install Dependencies
```bash
npm install
```

#### Step 3: Start Development Server
```bash
npm run dev
```

The frontend will start on `http://localhost:5173` (or another port if 5173 is occupied)

#### Step 4: Build for Production (Optional)
```bash
npm run build
```

### 4. Browser Extension Setup (`email-writer-exte`)

#### Step 1: Navigate to extension directory
```bash
cd email-writer-exte
```

#### Step 2: Load Extension in Chrome

1. Open Chrome and navigate to `chrome://extensions/`
2. Enable **Developer mode** (toggle in top-right corner)
3. Click **Load unpacked**
4. Select the `email-writer-exte` directory
5. The extension will be installed and ready to use

#### Step 3: Verify Installation

1. Navigate to [Gmail](https://mail.google.com)
2. Open any email thread
3. Click **Reply** or **Compose**
4. You should see an **"AI Reply"** button in the compose toolbar

---

## 📖 Usage

### Web Application

1. **Access the Application**: Open `http://localhost:5173` in your browser
2. **Enter Email Content**: Paste or type the original email content in the text area
3. **Select Tone** (Optional): Choose from:
   - None (default)
   - Professional
   - Casual
   - Friendly
4. **Generate Reply**: Click the "Generate Reply" button
5. **Copy Reply**: Use the "Copy to Clipboard" button to copy the generated reply

### Browser Extension

1. **Open Gmail**: Navigate to [Gmail](https://mail.google.com)
2. **Select an Email**: Open any email thread you want to reply to
3. **Click Reply**: Start composing a reply
4. **Use AI Reply**: Click the **"AI Reply"** button in the compose toolbar
5. **Wait for Generation**: The button will show "Generating..." while processing
6. **Review & Send**: The generated reply will be automatically inserted into the compose box

---

## 🔌 API Documentation

### Base URL
```
http://localhost:8080/api/email
```

### Endpoints

#### Generate Email Reply

**POST** `/api/email/generate`

Generates an AI-powered email reply based on the provided email content and tone.

**Request Body:**
```json
{
  "emailContent": "Hello, I would like to schedule a meeting next week.",
  "tone": "professional"
}
```

**Request Parameters:**
- `emailContent` (string, required): The original email content to generate a reply for
- `tone` (string, optional): Desired tone for the reply. Options: `"professional"`, `"casual"`, `"friendly"`, or empty string for default

**Response:**
```
200 OK
Content-Type: text/plain

Thank you for reaching out. I'd be happy to schedule a meeting with you next week. Could you please let me know your preferred dates and times? I'll check my availability and get back to you promptly.
```

**Error Response:**
```
500 Internal Server Error
Error: [error message]
```

**CORS:** The API supports cross-origin requests from any origin (`*`).

---

## 📁 Project Structure

```
emailAssistant/
│
├── email-writer-sb/          # Spring Boot Backend
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/email/writer/
│   │   │   │       ├── EmailWriterSbApplication.java
│   │   │   │       └── app/
│   │   │   │           ├── EmailGeneratorController.java
│   │   │   │           ├── EmailGeneratorService.java
│   │   │   │           └── EmailRequest.java
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── test/
│   ├── pom.xml
│   └── mvnw
│
├── email-writer-react/          # React Frontend
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── main.jsx
│   │   └── index.css
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── eslint.config.js
│
├── email-writer-exte/           # Chrome Extension
│   ├── manifest.json
│   ├── content.js
│   └── content.css
│
└── README.md
```

---

## 🔧 Configuration

### Backend Configuration

The backend uses Spring Boot's `application.properties` for configuration:

```properties
spring.application.name=email-writer-sb
gemini.api.url=${GEMINI_URL}
gemini.api.key=${GEMINI_KEY}
```

**Important**: Update `EmailGeneratorService.java` to use `@Value` annotations instead of hardcoded values:

```java
@Value("${gemini.api.url}")
private String geminiApiUrl;

@Value("${gemini.api.key}")
private String geminiApiKey;
```

Then construct the URL properly:
```java
String url = geminiApiUrl + geminiApiKey;
```

### Frontend Configuration

The frontend is configured to connect to the backend at `http://localhost:8080`. To change this, update the API URL in `src/App.jsx`:

```javascript
const response = await axios.post(
  "http://localhost:8080/api/email/generate",  // Update this URL
  // ...
);
```

### Extension Configuration

The extension is configured to connect to `http://localhost:8080`. Update the API URL in `content.js` if your backend runs on a different port or host.

---

## 🧪 Testing

### Backend Testing

Run Spring Boot tests:
```bash
cd email-writer-sb
mvn test
```

### Frontend Testing

Run React tests (if configured):
```bash
cd email-writer-react
npm test
```

### Manual Testing

1. **Test Web Application**:
   - Start backend and frontend
   - Open web app in browser
   - Submit various email contents with different tones
   - Verify responses are generated correctly

2. **Test Browser Extension**:
   - Load extension in Chrome
   - Open Gmail
   - Test AI reply generation on different email types
   - Verify reply insertion works correctly

---

## 🐛 Troubleshooting

### Backend Issues

**Problem**: API returns error or connection refused
- **Solution**: Ensure backend is running on port 8080
- **Solution**: Verify Gemini API key is correct and has sufficient quota
- **Solution**: Check that environment variables are set correctly

**Problem**: CORS errors
- **Solution**: Verify `@CrossOrigin(origins="*")` is present in `EmailGeneratorController`

### Frontend Issues

**Problem**: Cannot connect to backend
- **Solution**: Verify backend is running
- **Solution**: Check API URL in `App.jsx` matches backend URL
- **Solution**: Check browser console for detailed error messages

### Extension Issues

**Problem**: "AI Reply" button doesn't appear
- **Solution**: Refresh Gmail page
- **Solution**: Check browser console for errors
- **Solution**: Verify extension is enabled in `chrome://extensions/`
- **Solution**: Ensure backend is running and accessible

**Problem**: Extension generates error
- **Solution**: Check that backend is running on `http://localhost:8080`
- **Solution**: Verify CORS is enabled on backend
- **Solution**: Check browser console for detailed error messages

---

## 🔒 Security Considerations

- **API Key Protection**: Never commit API keys to version control. Use environment variables or secure configuration management.
- **CORS Configuration**: The current CORS setup allows all origins (`*`). For production, restrict to specific origins.
- **Input Validation**: Consider adding validation for email content length and sanitization.
- **Rate Limiting**: Implement rate limiting to prevent API abuse.
- **HTTPS**: Use HTTPS in production environments.

---

## 🚧 Future Enhancements

- [ ] Support for multiple AI models (OpenAI, Claude, etc.)
- [ ] Email template library
- [ ] Multi-language support
- [ ] Email history and saved replies
- [ ] User authentication and profiles
- [ ] Batch email processing
- [ ] Email sentiment analysis
- [ ] Integration with other email providers (Outlook, Yahoo, etc.)
- [ ] Mobile app version
- [ ] Advanced tone customization options
- [ ] Email length optimization
- [ ] Subject line generation

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow Java coding conventions for backend code
- Use ESLint for frontend code formatting
- Write meaningful commit messages
- Add tests for new features
- Update documentation as needed

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👥 Authors

- **Your Name** - *Initial work*

---

## 🙏 Acknowledgments

- Google Gemini API for AI capabilities
- Spring Boot team for the excellent framework
- React and Material-UI communities
- All contributors and users of this project

---

## 📞 Support

For support, please open an issue in the repository or contact the maintainers.

---

<div align="center">

**Made with ❤️ using Spring Boot, React, and Google Gemini AI**

⭐ Star this repo if you find it helpful!

</div>

