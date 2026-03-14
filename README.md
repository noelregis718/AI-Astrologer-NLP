# Vedaz AI NLP: Your Personal AI Astrologer

> A full-stack astrology application powered by React, Flask, and Gemini 2.5 Pro.

Created by **Noel Regis** ([@noelregis718](https://github.com/noelregis718)).

## Overview

Vedaz AI NLP is a comprehensive astrology application that provides personalized horoscopes, personality insights, and an interactive Q&A feature for all your astrological inquiries. It leverages the power of Google's Gemini 2.5 Pro model on the backend (Flask) to generate accurate and insightful responses, presented through a responsive and user-friendly frontend (React).

### Key Features
*   **Personalized Horoscope Generation:** Get detailed insights into your zodiac sign, element, and personality traits based on your accurate birth details.
*   **Interactive Astrology Chat:** Ask any astrology-related questions and receive intelligent answers powered by Gemini 2.5 Pro.
*   **Modern Tech Stack:** Built with React 18 for a seamless UI and a robust Flask backend.

---

## Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

*   Node.js (for the frontend)
*   Python 3.x (for the backend)
*   A Google AI Studio API Key (for Gemini 2.5 Pro)

### Environment Variables

You need to add your Google AI API key to the backend environment. Create a `.env` file in the `backend` directory:

```env
GOOGLE_AI_API_KEY=your_api_key_here
```

### Installation & Execution

#### 1. Backend Setup (Flask)

Open a terminal and navigate to the backend directory:

```bash
cd backend
pip install -r requirements.txt
python app.py
```
*The backend server will start on `http://localhost:8002`.*

#### 2. Frontend Setup (React)

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
npm install
npm start
```
*The frontend application will start on `http://localhost:3000`.*

---

## API Documentation

The Flask backend exposes the following RESTful endpoints:

### `POST /horoscope`
Generates a complete horoscope profile based on birth details.

**Request Body:**
```json
{
   "name": "John Doe",
   "dateOfBirth": "YYYY-MM-DD",
   "timeOfBirth": "HH:MM",
   "placeOfBirth": "City, Country"
}
```

**Response:**
```json
{
   "zodiacSign": "Aries",
   "element": "Fire",
   "personalityTraits": ["Courageous", "Determined", "Confident"],
   "predictions": "...",
   "birthDetails": { ... }
}
```

### `POST /ask`
Answers specific astrology questions based on the provided birth context.

**Request Body:**
```json
{
   "question": "What does my career look like this year?",
   "birthDetails": {
      "name": "John Doe",
      "dateOfBirth": "YYYY-MM-DD",
      "timeOfBirth": "HH:MM",
      "placeOfBirth": "City, Country"
   }
}
```

**Response:**
```json
{
   "answer": "..."
}
```

---

## Author & Contact

**Noel Regis**
*   **GitHub**: [@noelregis718](https://github.com/noelregis718)
*   **Email**: noelregis718@gmail.com

## License
This project is open source and available under the [MIT License](LICENSE).
