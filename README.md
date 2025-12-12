# 🏥 MediNotes Pro - AI Healthcare SaaS Application

An AI-powered healthcare consultation assistant that transforms doctor's notes into professional medical summaries, actionable next steps, and patient-friendly email communications.

![Next.js](https://img.shields.io/badge/Next.js-16.0.7-black?style=flat-square&logo=next.js)
![React](https://img.shields.io/badge/React-19.2.1-blue?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue?style=flat-square&logo=typescript)
![Python](https://img.shields.io/badge/Python-3.12-yellow?style=flat-square&logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-Latest-green?style=flat-square&logo=fastapi)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.0-38B2AC?style=flat-square&logo=tailwind-css)

## 🌟 Features

### Core Functionality
- **📋 Professional Medical Summaries**: Generate comprehensive medical record summaries from consultation notes
- **✅ Action Items**: Automatically extract clear next steps and follow-up actions for every consultation
- **📧 Patient Email Drafts**: Create patient-friendly email communications in plain language
- **🔐 Secure Authentication**: Clerk-based authentication with user management
- **⚡ Real-time Streaming**: AI-powered responses with streaming for instant feedback
- **🌓 Dark Mode Support**: Beautiful UI with light and dark theme support

### Technical Highlights
- **HIPAA Compliant Architecture**: Secure handling of patient data
- **Responsive Design**: Works seamlessly across desktop, tablet, and mobile devices
- **Modern UI/UX**: Glassmorphism effects, gradient backgrounds, and smooth animations
- **Type-Safe**: Full TypeScript implementation for frontend
- **Docker Support**: Containerized deployment ready for cloud platforms

## 🏗️ Architecture

### Frontend Stack
- **Framework**: Next.js 16 (Pages Router)
- **UI Library**: React 19
- **Styling**: TailwindCSS 4 with custom design system
- **Authentication**: Clerk
- **Markdown Rendering**: react-markdown with GFM support
- **Type Safety**: TypeScript 5

### Backend Stack
- **API Framework**: FastAPI (Python)
- **AI Integration**: OpenAI GPT-5-nano
- **Authentication**: Clerk JWT verification
- **Streaming**: Server-Sent Events (SSE)

### Deployment
- **Containerization**: Multi-stage Docker build
- **Frontend**: Static export served by FastAPI
- **Backend**: Uvicorn ASGI server
- **Port**: 5000 (configurable)

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** 20.x or higher
- **npm** or **yarn** or **pnpm** or **bun**
- **Python** 3.12 or higher
- **Docker** (optional, for containerized deployment)

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone <repository-url>
cd AI_Healthcare_SaaS_App
```

### 2. Environment Setup

Create a `.env` file in the root directory with the following variables:

```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
CLERK_JWKS_URL=your_clerk_jwks_url

# OpenAI API
OPENAI_API_KEY=your_openai_api_key
```

### 3. Install Frontend Dependencies
```bash
npm install
# or
yarn install
# or
pnpm install
```

### 4. Install Backend Dependencies
```bash
pip install -r requirements.txt
```

### 5. Run Development Server

#### Frontend Only (Next.js)
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

#### Backend API (FastAPI)
```bash
cd api
uvicorn server:app --reload --port 5000
```
API will be available at [http://localhost:5000](http://localhost:5000)

## 🐳 Docker Deployment

### Build the Docker Image
```bash
docker build \
  --build-arg NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_key \
  -t medinotes-pro .
```

### Run the Container
```bash
docker run -p 5000:5000 \
  -e CLERK_SECRET_KEY=your_secret \
  -e CLERK_JWKS_URL=your_jwks_url \
  -e OPENAI_API_KEY=your_api_key \
  medinotes-pro
```

Access the application at [http://localhost:5000](http://localhost:5000)

## 📁 Project Structure

```
AI_Healthcare_SaaS_App/
├── api/                      # Backend API
│   ├── server.py            # FastAPI server with streaming
│   └── index.py             # Additional API utilities
├── pages/                    # Next.js pages
│   ├── _app.tsx             # App wrapper with Clerk provider
│   ├── _document.tsx        # Custom document
│   ├── index.tsx            # Landing page
│   └── product.tsx          # Main consultation assistant
├── public/                   # Static assets
├── styles/                   # Global styles
│   └── globals.css          # TailwindCSS configuration
├── .env                      # Environment variables (not in git)
├── .dockerignore            # Docker ignore rules
├── .gitignore               # Git ignore rules
├── Dockerfile               # Multi-stage Docker build
├── next.config.ts           # Next.js configuration
├── package.json             # Node dependencies
├── requirements.txt         # Python dependencies
├── tailwind.config.ts       # TailwindCSS configuration
└── tsconfig.json            # TypeScript configuration
```

## 🔑 Key Components

### Landing Page (`pages/index.tsx`)
- Hero section with gradient text effects
- Feature cards with glassmorphism design
- Clerk authentication integration
- Responsive navigation

### Consultation Assistant (`pages/product.tsx`)
- Patient information form with date picker
- Consultation notes textarea
- Real-time AI streaming responses
- Markdown rendering with syntax highlighting
- Three-section output: Summary, Next Steps, Patient Email

### API Server (`api/server.py`)
- `/api/consultation` - POST endpoint for generating summaries
- `/health` - Health check endpoint
- Clerk JWT authentication middleware
- OpenAI streaming integration
- CORS configuration for frontend

## 🎨 Design System

The application uses a modern design system with:
- **Color Palette**: Blue/Indigo gradients for primary actions
- **Typography**: System fonts with proper hierarchy
- **Spacing**: Consistent padding and margins
- **Effects**: Glassmorphism, gradients, shadows, and hover states
- **Animations**: Smooth transitions and transform effects

## 🔒 Security Features

- **Authentication**: Clerk-based user authentication
- **Authorization**: JWT token verification on API endpoints
- **CORS**: Configured for secure cross-origin requests
- **Environment Variables**: Sensitive data stored in .env files
- **HIPAA Compliance**: Designed with healthcare data security in mind

## 📝 API Documentation

### POST `/api/consultation`

Generate AI-powered consultation summary.

**Request Body:**
```json
{
  "patient_name": "John Doe",
  "date_of_visit": "2025-12-12",
  "notes": "Patient presents with..."
}
```

**Response:**
Server-Sent Events stream with markdown-formatted content containing:
1. Summary of visit for doctor's records
2. Next steps for the doctor
3. Draft email to patient

**Authentication:**
Requires valid Clerk JWT token in Authorization header.

## 🛠️ Development

### Build for Production
```bash
npm run build
```

### Run Production Build
```bash
npm start
```

### Linting
```bash
npm run lint
```

## 🌐 Deployment Options

### Vercel (Recommended for Frontend)
1. Connect your GitHub repository to Vercel
2. Configure environment variables
3. Deploy automatically on push

### AWS App Runner (Full Stack)
1. Build Docker image
2. Push to ECR (Elastic Container Registry)
3. Create App Runner service
4. Configure environment variables
5. Deploy

### Other Platforms
- **Railway**: Docker-based deployment
- **Render**: Docker or native deployment
- **Google Cloud Run**: Container deployment
- **Azure Container Apps**: Container deployment

## 📚 Learn More

### Next.js Resources
- [Next.js Documentation](https://nextjs.org/docs) - Learn about Next.js features and API
- [Learn Next.js](https://nextjs.org/learn) - Interactive Next.js tutorial
- [Next.js GitHub](https://github.com/vercel/next.js) - Contribute and provide feedback

### FastAPI Resources
- [FastAPI Documentation](https://fastapi.tiangolo.com/) - FastAPI features and guides
- [Uvicorn Documentation](https://www.uvicorn.org/) - ASGI server documentation

### Authentication
- [Clerk Documentation](https://clerk.com/docs) - Authentication and user management

### AI Integration
- [OpenAI API Documentation](https://platform.openai.com/docs) - OpenAI API reference

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License.

## 🐛 Known Issues & Troubleshooting

### Issue: Clerk Authentication Not Working
- Verify `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` is set correctly
- Ensure Clerk secret keys are configured in backend
- Check JWKS URL is accessible

### Issue: OpenAI API Errors
- Verify `OPENAI_API_KEY` is valid
- Check API quota and billing status
- Ensure model name is correct (currently using `gpt-5-nano`)

### Issue: Docker Build Fails
- Ensure all environment variables are passed as build args
- Check Node.js and Python versions in Dockerfile
- Verify network connectivity for package downloads

## 📞 Support

For support and questions:
- Open an issue on GitHub
- Check existing documentation
- Review Clerk and OpenAI documentation for API-specific issues

## 🎯 Roadmap

Future enhancements planned:
- [ ] Multi-language support
- [ ] Voice-to-text note taking
- [ ] Integration with EHR systems
- [ ] Advanced analytics dashboard
- [ ] Customizable templates
- [ ] Team collaboration features
- [ ] Mobile app (React Native)

---

**Built with ❤️ for healthcare professionals**
# healthcare-ai-consultation-assistant
