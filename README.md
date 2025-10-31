# BookIt: Experiences & Slots

A fullstack web application for booking travel experiences with slot management. Built with React, TypeScript, Node.js, Express, and MongoDB.

## 🌐 Live Demo

**🔗 [Visit Live Website](https://bookit-frontend-orpin.vercel.app/)**

- **Frontend**: https://bookit-frontend-orpin.vercel.app/
- **Backend API**: https://bookit-backend-pdai.onrender.com/api

## 🚀 Features

- **Browse Experiences**: View a grid of available travel experiences with images, prices, and locations
- **Search Functionality**: Search experiences by title or location
- **Experience Details**: View detailed information about each experience with date selection
- **Slot Booking**: Select dates, adjust quantity, and see real-time price calculations
- **Checkout Process**: Complete booking with user information and promo code support
- **Booking Confirmation**: Receive a unique reference ID for each booking
- **Responsive Design**: Mobile-friendly UI matching the provided Figma design

## 🛠️ Tech Stack

### Frontend
- **React 19** with TypeScript
- **Vite** for fast development and building
- **TailwindCSS** for styling
- **React Router** for navigation
- **Axios** for API calls
- **Lucide React** for icons

### Backend
- **Node.js** with Express
- **MongoDB** with Mongoose
- **CORS** enabled for cross-origin requests
- **Nanoid** for generating unique booking references

## 📋 Prerequisites

- Node.js (v18 or higher)
- MongoDB (local or Atlas)
- npm or yarn

## 🔧 Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd "Books project"
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file in the backend directory:

```env
PORT=8000
MONGODB_URI=mongodb://localhost:27017/bookit
```

For MongoDB Atlas, use:
```env
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/bookit
```

### 3. Frontend Setup

```bash
cd frontend
npm install
```

Create a `.env` file in the frontend directory:

```env
VITE_API_BASE_URL=http://localhost:8000/api
```

## 🚀 Running the Application

### Start Backend Server

```bash
cd backend
npm run dev
```

The backend will run on `http://localhost:8000`

### Start Frontend Development Server

```bash
cd frontend
npm run dev
```

The frontend will run on `http://localhost:5173`

## 📊 Database Setup

### Seed Sample Data

You can manually add experiences to MongoDB or use MongoDB Compass/Shell:

```javascript
db.experiences.insertMany([
  {
    title: "Kayaking",
    location: "Udupi",
    price: 999,
    image: "https://images.unsplash.com/photo-1544551763-46a013bb70d5",
    description: "Curated small-group experience. Certified guide. Safety first with gear included. Helmet and Life jackets along with an expert will accompany in kayaking."
  },
  {
    title: "Nandi Hills Sunrise",
    location: "Bangalore",
    price: 899,
    image: "https://images.unsplash.com/photo-1506905925346-21bda4d32df4",
    description: "Curated small-group experience. Certified guide. Safety first with gear included."
  }
])
```

### Add Promo Codes

```javascript
db.promocodes.insertMany([
  { code: "SAVE10", discount: 10, type: "PERCENTAGE", isActive: true },
  { code: "FLAT100", discount: 100, type: "FLAT", isActive: true }
])
```

## 🌐 API Endpoints

### Experiences
- `GET /api/experiences` - Get all experiences
- `GET /api/experiences/:id` - Get single experience by ID

### Bookings
- `POST /api/bookings` - Create a new booking
  ```json
  {
    "fullName": "John Doe",
    "email": "john@example.com",
    "bookingDate": "2025-10-22",
    "quantity": 1,
    "totalAmount": 958,
    "experienceId": "..."
  }
  ```

### Promo Codes
- `POST /api/promo/validate` - Validate promo code
  ```json
  {
    "code": "SAVE10"
  }
  ```

## 📱 Application Flow

1. **Home Page** → Browse all experiences with search functionality
2. **Details Page** → Select date, adjust quantity, view pricing
3. **Checkout Page** → Enter personal info, apply promo codes
4. **Confirmation Page** → View booking reference ID

## 🎨 Design

The UI follows the Figma design specifications with:
- Clean, modern interface
- Yellow (#FCD34D) accent color for CTAs
- Responsive grid layouts
- Proper spacing and typography
- Smooth transitions and hover effects

## 🏗️ Project Structure

```
Books project/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   ├── bookingController.js
│   │   ├── experienceController.js
│   │   └── promoController.js
│   ├── models/
│   │   ├── Booking.js
│   │   ├── Experience.js
│   │   └── PromoCode.js
│   ├── routes/
│   │   └── api.js
│   ├── .env
│   ├── index.js
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ExperienceCard.tsx
│   │   │   └── Header.tsx
│   │   ├── pages/
│   │   │   ├── CheckoutPage.tsx
│   │   │   ├── ConfirmationPage.tsx
│   │   │   ├── DetailsPage.tsx
│   │   │   └── HomePage.tsx
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   ├── .env
│   ├── index.html
│   ├── package.json
│   └── vite.config.ts
└── README.md
```

## 🔒 Environment Variables

### Backend (.env)
- `PORT` - Server port (default: 8000)
- `MONGODB_URI` - MongoDB connection string

### Frontend (.env)
- `VITE_API_BASE_URL` - Backend API URL

## 🚢 Deployment

This application is deployed and live at:
- **Frontend (Vercel)**: https://bookit-frontend-orpin.vercel.app/
- **Backend (Render)**: https://bookit-backend-pdai.onrender.com/api

### Backend Deployment (Render)
1. Push code to GitHub
2. Connect repository to Render
3. Set environment variables (`PORT`, `MONGODB_URI`)
4. Deploy automatically on git push

### Frontend Deployment (Vercel)
1. Connect GitHub repository to Vercel
2. Set root directory to `frontend`
3. Add environment variable: `VITE_API_BASE_URL`
4. Deploy automatically on git push

## 🐛 Troubleshooting

### CORS Issues
Ensure backend has CORS enabled and frontend API URL is correct.

### MongoDB Connection
Check MongoDB URI and ensure database is running.

### Port Conflicts
Change ports in .env files if default ports are in use.

## 📝 License

ISC

## 👥 Author

Fullstack Intern Assignment - Highway Delite
