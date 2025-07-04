# NaviGo Trip Planner

NaviGo Trip Planner is a modern web application for planning trips, exploring destinations, and managing your travel itineraries. It leverages AI to generate travel plans and integrates with Firebase for data storage.

## Features
- AI-powered travel plan generation (Gemini API)
- Firebase integration for user data and trips
- Responsive and modern UI
- Secure API key management using environment variables
- Modular React component structure

## Getting Started

### Prerequisites
- Node.js (v16 or higher recommended)
- npm or yarn

### Installation
1. Clone the repository:
   ```sh
   git clone https://github.com/adityapawar327/NaviGo-Trip-Planner.git
   cd NaviGo-Trip-Planner
   ```
2. Install dependencies:
   ```sh
   npm install
   # or
   yarn install
   ```
3. Create a `.env` file in the root directory and add your API keys:
   ```env
   VITE_FIREBASE_API_KEY=your_firebase_api_key
   VITE_FIREBASE_AUTH_DOMAIN=your_firebase_auth_domain
   VITE_FIREBASE_PROJECT_ID=your_firebase_project_id
   VITE_FIREBASE_STORAGE_BUCKET=your_firebase_storage_bucket
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_firebase_messaging_sender_id
   VITE_FIREBASE_APP_ID=your_firebase_app_id
   VITE_FIREBASE_MEASUREMENT_ID=your_firebase_measurement_id
   VITE_GEMINI_API_KEY=your_gemini_api_key
   ```

### Running the App
```sh
npm run dev
# or
yarn dev
```

The app will be available at `http://localhost:5173` by default.

## Project Structure
- `src/` - Main source code
  - `components/` - UI and custom components
  - `service/` - API and Firebase integration
  - `hooks/` - Custom React hooks
  - `constants/` - App constants
- `.env` - Environment variables (not committed to git)

## Security
- **Never commit your `.env` file or API keys to version control.**
- All sensitive keys are loaded from environment variables using `import.meta.env`.

## License
MIT

---

For any issues or feature requests, please open an issue on GitHub.
