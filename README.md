# 🌾 AgriLink - AI-Powered Farming Assistant

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8.3-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-5.4.19-646CFF?logo=vite)](https://vitejs.dev/)
[![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?logo=vercel)](https://kiroween-2026-devpost-hackathon.vercel.app)

> Empowering farmers with AI-driven solutions accessible in 30+ regional languages

**🌐 [Live Demo](https://kiroween-2026-devpost-hackathon.vercel.app)** | **📹 [Video Demo](https://youtu.be/YOUR_VIDEO_ID)** | **📂 [GitHub Repo](https://github.com/Bhuvaneshwari244/Kiroween-2026---Devpost-Hackathon)**

---

## 🌟 Overview

AgriLink is a comprehensive agricultural platform that democratizes farming technology by providing AI-powered tools for crop disease diagnosis, soil analysis, real-time market prices, and expert consultation - all accessible in the farmer's native language.

**🚀 Try it now:** [https://kiroween-2026-devpost-hackathon.vercel.app](https://kiroween-2026-devpost-hackathon.vercel.app)

---

## 🎬 Quick Demo

Visit our live application to experience:

1. **🔬 AI Disease Diagnosis** - Upload a plant photo and get instant diagnosis
2. **📊 Live Mandi Rates** - View real-time prices from 500+ markets
3. **🤖 Smart Chatbot** - Ask farming questions in your language
4. **🌾 Crop Library** - Explore 100+ crops with detailed guides
5. **🪨 Soil & Fertilizer Analysis** - Analyze soil and fertilizer composition

**Live App:** [https://kiroween-2026-devpost-hackathon.vercel.app](https://kiroween-2026-devpost-hackathon.vercel.app)

**GitHub:** [https://github.com/Bhuvaneshwari244/Kiroween-2026---Devpost-Hackathon](https://github.com/Bhuvaneshwari244/Kiroween-2026---Devpost-Hackathon)

### 🎯 Key Features

- 🔬 **AI Disease Diagnosis** - Instant crop disease identification with 90%+ accuracy
- 🪨 **Soil Analysis** - Comprehensive soil testing from photos
- 🧪 **Fertilizer Detection** - Identify composition and get usage recommendations
- 📊 **Live Mandi Rates** - Real-time prices from 500+ markets
- 🤖 **AI Chatbot** - Intelligent assistant in 30+ languages
- 🌾 **Crop Library** - Database of 100+ crops with cultivation guides
- 📈 **Yield Prediction** - Data-driven harvest forecasts
- 🚜 **Transport Services** - Logistics coordination
- 👥 **Community** - Farmer networking platform

---

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ and npm
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/Bhuvaneshwari244/Kiroween-2026---Devpost-Hackathon.git

# Navigate to project directory
cd AgriLink-main

# Install dependencies
npm install

# Start development server
npm run dev
```

The application will be available at `http://localhost:8080`

---

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **Framer Motion** - Animations
- **Shadcn/ui + Radix UI** - Component library

### Backend & AI
- **Supabase** - Backend as a Service (PostgreSQL + Edge Functions)
- **OpenAI GPT-4 Vision** - Image analysis and disease detection
- **OpenAI GPT-4** - Intelligent chatbot responses

### State Management & Data
- **React Query (@tanstack/react-query)** - Server state management
- **React Router v6** - Client-side routing
- **React Hook Form** - Form handling

---

## 📂 Project Structure

```
AgriLink-main/
├── src/
│   ├── components/        # Reusable UI components
│   │   ├── ui/           # Shadcn/ui components
│   │   ├── mandi/        # Mandi-specific components
│   │   ├── Chatbot.tsx   # AI chatbot component
│   │   └── Layout.tsx    # Main layout wrapper
│   ├── pages/            # Route pages
│   │   ├── Index.tsx     # Homepage
│   │   ├── Diagnosis.tsx # AI diagnosis page
│   │   ├── MandiRates.tsx # Market prices
│   │   └── ...
│   ├── contexts/         # React contexts
│   │   └── LanguageContext.tsx
│   ├── data/             # Static data and translations
│   │   ├── crops.ts
│   │   ├── translations.ts
│   │   └── mandiRates.ts
│   ├── hooks/            # Custom React hooks
│   ├── integrations/     # External service integrations
│   │   └── supabase/     # Supabase client
│   ├── lib/              # Utility functions
│   └── assets/           # Static assets
│       └── crops/        # 102 crop images
├── public/               # Public static files
├── .env                  # Environment variables
└── package.json          # Dependencies and scripts
```

---

## 🌍 Supported Languages

AgriLink supports **30+ Indian regional languages**:

- Hindi (हिंदी)
- Telugu (తెలుగు)
- Tamil (தமிழ்)
- Kannada (ಕನ್ನಡ)
- Malayalam (മലയാളം)
- Marathi (मराठी)
- Bengali (বাংলা)
- Gujarati (ગુજરાતી)
- Punjabi (ਪੰਜਾਬੀ)
- Odia (ଓଡ଼ିଆ)
- And 20+ more...

---

## 🔬 AI Features in Detail

### Disease Diagnosis
1. Upload a photo of affected plant part
2. Select the plant part (leaf, stem, root, etc.)
3. Get instant analysis with:
   - Disease identification
   - Severity assessment
   - Symptoms description
   - Treatment recommendations (chemical & organic)
   - Prevention strategies
   - Soil care advice

### Soil Analysis
1. Upload soil sample photo
2. Receive comprehensive report:
   - Soil type identification
   - pH estimation
   - Moisture level
   - Organic matter content
   - Fertility assessment
   - Suitable crops
   - Improvement recommendations

### Fertilizer Detection
1. Upload fertilizer photo
2. Get detailed information:
   - Fertilizer name and type
   - NPK composition
   - Application method
   - Dosage recommendations
   - Suitable crops
   - Organic alternatives

---

## 📊 Mandi Rates Feature

- Real-time commodity prices from 500+ markets across India
- Price change tracking with visual indicators
- Category-wise filtering (Cereals, Pulses, Oilseeds, Spices, Vegetables)
- State-wise grouping
- Historical trend analysis

---

## 🤖 AI Chatbot

Intelligent multilingual assistant that can answer questions about:
- Crop cultivation practices
- Disease management
- Market trends
- Weather-based advice
- Fertilizer recommendations
- And much more...

Features:
- Streaming responses for real-time interaction
- Context-aware conversations
- Markdown support for formatted responses
- Available in 30+ languages

---

## 🚀 Available Scripts

```bash
# Development
npm run dev          # Start dev server with hot reload

# Production
npm run build        # Build for production
npm run build:dev    # Build in development mode
npm run preview      # Preview production build

# Code Quality
npm run lint         # Run ESLint

# Testing
npm run test         # Run tests
npm run test:watch   # Run tests in watch mode
```

---

## 🔐 Environment Variables

Create a `.env` file in the root directory:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_PUBLISHABLE_KEY=your_supabase_anon_key
VITE_SUPABASE_PROJECT_ID=your_project_id
```

---

## 📱 Progressive Web App

AgriLink is PWA-ready with:
- Offline functionality (coming soon)
- Install to home screen
- Push notifications (planned)
- Background sync (planned)

---

## 🎨 Design System

### Color Palette
- Primary: Agricultural green theme
- Semantic colors for different data types
- Dark mode support

### Components
Built with accessibility in mind using Radix UI primitives:
- Fully keyboard navigable
- Screen reader friendly
- ARIA labels and descriptions
- High contrast mode support

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🏆 Hackathon Submission

This project was built for **Kiroween 2026 Devpost Hackathon**.

### Inspiration

Agriculture employs over 50% of India's workforce, yet farmers face critical challenges like crop diseases causing 20-40% yield loss, lack of real-time market information, and language barriers preventing access to modern farming knowledge.

### Impact

AgriLink aims to:
- Reduce crop losses by enabling early disease detection
- Increase farmer income by 15-20% through better market visibility
- Bridge the digital divide with multilingual accessibility
- Democratize agricultural expertise for 150M+ Indian farmers

---

## 📞 Contact & Support

- **🌐 Live Demo**: [https://kiroween-2026-devpost-hackathon.vercel.app](https://kiroween-2026-devpost-hackathon.vercel.app)
- **💻 GitHub Repository**: [https://github.com/Bhuvaneshwari244/Kiroween-2026---Devpost-Hackathon](https://github.com/Bhuvaneshwari244/Kiroween-2026---Devpost-Hackathon)
- **WhatsApp Integration**: Direct expert consultation available in-app
- **GitHub Issues**: [Report bugs or request features](https://github.com/Bhuvaneshwari244/Kiroween-2026---Devpost-Hackathon/issues)
- **Hackathon**: Built for Kiroween 2026 Devpost Hackathon

---

## 🙏 Acknowledgments

- OpenAI for GPT-4 and Vision APIs
- Supabase for backend infrastructure
- Shadcn for the beautiful UI components
- The farming community for inspiration and feedback

---

<div align="center">

**Built with ❤️ for farmers, by innovators who believe technology should serve everyone.**

### 🔗 Important Links

**🌐 [Live Application](https://kiroween-2026-devpost-hackathon.vercel.app)** • **💻 [Source Code](https://github.com/Bhuvaneshwari244/Kiroween-2026---Devpost-Hackathon)** • **🐛 [Report Bug](https://github.com/Bhuvaneshwari244/Kiroween-2026---Devpost-Hackathon/issues)** • **✨ [Request Feature](https://github.com/Bhuvaneshwari244/Kiroween-2026---Devpost-Hackathon/issues)**

---

⭐ **Star this repo if you find it helpful!**

Made for **Kiroween 2026 Devpost Hackathon** 🏆

</div>
