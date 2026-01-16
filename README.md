# TravelOn Frontend

Modern React frontend for TravelOn travel booking platform with secure authentication.

**Live Website:** [https://travelon-sand.vercel.app/](https://travelon-sand.vercel.app/)

## Features

- User registration and login
- Protected booking page
- Responsive design with TailwindCSS
- Real-time form validation
- JWT-based authentication
- Modern UI with smooth animations

## Tech Stack

- React 18
- Vite
- React Router DOM
- TailwindCSS
- Axios

## Setup

1. Install dependencies:
```bash
npm install
```

2. Create `.env` file (optional):
```env
VITE_API_URL=http://localhost:5000
```

3. Start development server:
```bash
npm run dev
```

4. Build for production:
```bash
npm run build
```

## Project Structure

```
frontend/
├── src/
│   ├── components/    # Reusable components
│   ├── pages/         # Page components
│   ├── context/       # React Context (Auth)
│   ├── services/      # API service layer
│   ├── config/        # Configuration
│   └── App.jsx        # Main app component
├── public/            # Static assets
└── vite.config.js     # Vite configuration
```

## Pages

- Home - Landing page with trip categories
- Login - User login page
- Signup - User registration page
- Booking - Trip booking page (protected)
- About - About page
- Contact - Contact page
- NotFound - 404 error page

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| VITE_API_URL | Backend API URL | https://backend-travelon.onrender.com |

## Deployment

The frontend is deployed on Vercel. Set `VITE_API_URL` environment variable in Vercel dashboard pointing to your backend URL.

## Development

- Development server runs on `http://localhost:5173`
- Hot module replacement enabled
- Production build output in `dist/` directory
