# Project Chronos - Unified Digital Analysis Platform

Project Chronos is a unified application providing three core AI-powered analysis capabilities:

- **Audio Analysis**: Transcribe and analyze audio files with background noise handling, speaker separation, and contextual source referencing
- **Text Analysis**: Reconstruct fragmented text from internet forums, chat rooms, and social media; expand abbreviations and provide cultural context
- **Image Analysis**: Analyze historical internet artifacts and digital images using Google Gemini Vision API to identify era, platform, design elements, and historical significance

## Prerequisites

- Node.js 18.x or later
- Google Generative AI API key

## Getting Started

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd project-chronos
   ```

2. **Install dependencies**
   ```bash
   npm install --legacy-deps
   ```

3. **Set up environment variables**
   
   Create a `.env.local` file in the root directory with your Google Generative AI API key:
   ```
   GEMINI_API_KEY=your_google_gemini_api_key_here
   GOOGLE_GEMINI_API_KEY=your_google_gemini_api_key_here
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Build for production**
   ```bash
   npm run build
   ```

6. **Start production server**
   ```bash
   npm run start
   ```

## Features

### Audio Fragment Cleaner
Transform poor quality audio into clean, accurate transcriptions. Handles background noise, fast speech, accents, and damaged recordings with ease.

### Text Analysis
Reconstruct fragmented historical web content using Google Gemini AI and contextual web searches. Piece together digital artifacts from early internet to modern times.

### Image Analysis
Analyze historical internet artifacts and digital images for archaeological insights and context using Google Gemini Vision API.

## Technology Stack

- **Framework**: Next.js 15.3.5 (App Router) with React 19
- **Styling**: Tailwind CSS with `tailwindcss-animate` and `class-variance-authority`
- **UI Components**: Radix UI primitives and Lucide React icons
- **AI Integration**: Google Generative AI SDK v0.24.1
- **Utilities**: TypeScript v5, Zod for validation, React Hook Form, Framer Motion for animations

## Development

The application is accessible at [http://localhost:3000](http://localhost:3000) by default. If port 3000 is in use, Next.js will automatically use the next available port.
