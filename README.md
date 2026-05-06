# Fable Weaver

Fable Weaver is an AI-powered story generation web application built using React, TypeScript, and Vite. The application uses the Gemini API to generate creative stories based on user inputs such as genre, tone, protagonist, setting, plot points, word count, and language.

---

# Features

* Generate unique AI-powered stories
* Choose story genre and tone
* Customize protagonist and setting
* Add plot points for better storytelling
* Set desired word count
* Multi-language story generation support
* Fast and responsive UI using React + Vite

---

# Tech Stack

## Frontend

* React
* TypeScript
* Vite
* CSS

## AI Integration

* Google Gemini API

---

# Project Structure

```bash
fable-weaver/
│
├── src/
│   ├── services/
│   │   └── geminiService.ts
│   ├── App.tsx
│   ├── main.tsx
│   ├── index.css
│   └── vite-env.d.ts
│
├── .env.local
├── package.json
├── vite.config.ts
├── tsconfig.json
└── README.md
```

---

# Installation

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/fable-weaver.git
```

## 2. Navigate to Project Folder

```bash
cd fable-weaver
```

## 3. Install Dependencies

```bash
npm install
```

---

# Gemini API Setup

## Step 1: Get Gemini API Key

Go to Google AI Studio and generate an API key.

## Step 2: Create Environment File

Create a file named:

```bash
.env.local
```

Add the following:

```env
VITE_GEMINI_API_KEY=your_api_key_here
```

Important:

* Do not use quotes
* Do not add spaces around '='
* Environment variable must start with `VITE_`

---

# Run the Project

Start the development server:

```bash
npm run dev
```

The application will run on:

```bash
http://localhost:5173
```

---

# Build for Production

```bash
npm run build
```

---

# Preview Production Build

```bash
npm run preview
```

---

# Example Usage

1. Enter story genre
2. Select tone
3. Add protagonist details
4. Define story setting
5. Add plot points
6. Set word count
7. Click Generate Story

The AI will generate a complete story based on the provided inputs.

---

# Common Issues and Fixes

## API Key Missing Error

If you see:

```bash
API key is missing
```

Fix:

* Ensure `.env.local` exists in the project root
* Verify the API key format
* Restart the Vite server after editing `.env.local`

---

## TypeScript Error: Property 'env' does not exist on type 'ImportMeta'

Create:

```bash
src/vite-env.d.ts
```

Add:

```ts
/// <reference types="vite/client" />
```

---

# Future Enhancements

* Story saving functionality
* PDF export
* User authentication
* Dark mode
* Story sharing
* Voice narration
* AI image generation for stories

---

# Author

Deepika P

B.Tech Artificial Intelligence and Data Science Student

Interested in:

* Web Development
* Data Analytics
* Data Visualization
* AI Applications

---

# License

This project is open-source and available under the MIT License.
