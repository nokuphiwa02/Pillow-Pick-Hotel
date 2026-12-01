<img src="https://socialify.git.ci/nokuphiwa02/Pillow-Pick-Hotel/image?language=1&owner=1&name=1&stargazers=1&theme=Light" alt="Pillow-Pick-Hotel" width="640" height="320" />
# 🏨 Pillow-Pick-Hotel

**Pillow-Pick-Hotel** is a full-stack hotel accommodation booking web application that allows users to discover accommodations, explore rooms, manage their bookings, and enjoy a seamless booking experience. The platform also provides administrative functionality for managing hotels, rooms, users, bookings, and other hotel-related operations.

The application is built using React, TypeScript, Redux Toolkit, Node.js, Express, and PostgreSQL.

---

## 📌 Overview

Pillow-Pick-Hotel aims to simplify the accommodation booking process by providing a user-friendly platform where guests can explore available accommodations, make bookings, manage their profiles, and handle payments.

Administrators have access to management features that help maintain accommodations, rooms, users, and bookings.

---

## ✨ Features

### 👤 Authentication & User Management
- User registration and login
- Google authentication
- JWT-based authentication
- Protected routes
- User profile management
- Admin user management

### 🏨 Hotel Management
- Browse available hotels and accommodations
- View hotel details
- Add new hotels
- Update hotel information
- Delete hotels
- Upload hotel images

### 🛏️ Room Management
- View available rooms
- Explore room details
- Add new rooms
- Update room information
- Delete rooms
- Upload room images

### 📅 Booking Management
- Create accommodation bookings
- View bookings
- Retrieve booking details
- Manage and cancel bookings

### ❤️ Favourites
- Add accommodations to favourites
- View favourite accommodations
- Retrieve favourite items
- Remove accommodations from favourites

### ⭐ Reviews
- Submit accommodation reviews
- View reviews
- Retrieve individual reviews
- Delete reviews

### 💳 Payments
- Payment integration using Paystack
- Payment verification
- View payment records
- Retrieve personal payment history

### 👤 Profile Management
- Create user profiles
- View profile information
- Update personal details

### 🖼️ Image Uploads
- Upload and manage hotel images
- Upload and manage room images
- Cloudinary integration for image storage

### 📊 Admin Dashboard
- Manage accommodations
- Manage rooms
- Manage users
- Manage bookings
- Monitor hotel-related activities

---

## 🛠️ Technologies Used

### Frontend

- React
- TypeScript
- Vite
- Redux Toolkit
- React Redux
- React Router
- CSS Modules
- Google OAuth

### Backend

- Node.js
- Express.js
- TypeScript
- PostgreSQL
- JWT (JSON Web Tokens)
- bcryptjs
- Express Validator
- Multer

### Services & Tools

- Neon – PostgreSQL database hosting
- Cloudinary – image storage
- Paystack – payment processing
- Google OAuth – Google authentication
- Render – backend deployment
- Vercel / Render – frontend deployment
- Git & GitHub – version control

---

## 📂 Project Structure

```text
Pillow-Pick-Hotel/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── navbar/
│   │   │   ├── HotelCard/
│   │   │   ├── HotelDetailCard/
│   │   │   ├── RoomModal/
│   │   │   ├── HotelModal/
│   │   │   ├── PaymentModal/
│   │   │   └── page/
│   │   │
│   │   ├── redux/
│   │   │   ├── HotelSlice.ts
│   │   │   ├── RoomSlice.ts
│   │   │   ├── BookingSlice.ts
│   │   │   ├── UserSlice.ts
│   │   │   ├── LoginSlice.ts
│   │   │   ├── registerSlice.ts
│   │   │   ├── ProfileSlice.ts
│   │   │   ├── PaymentSlice.ts
│   │   │   ├── ReviewSlice.ts
│   │   │   ├── ImageSlice.ts
│   │   │   └── FavourateSlice.ts
│   │   │
│   │   ├── App.tsx
│   │   ├── main.tsx
│   │   └── index.css
│   │
│   ├── store.ts
│   ├── package.json
│   └── vite.config.ts
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── routes/
│   │   ├── service/
│   │   ├── Types/
│   │   └── server.ts
│   │
│   ├── package.json
│   └── tsconfig.json
│
└── README.md
```

---

## 🚀 Getting Started

Follow these steps to run the application locally.

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- Git
- PostgreSQL database (or a Neon PostgreSQL database)

---

### 1. Clone the Repository

```bash
git clone https://github.com/nokuphiwa02/Pillow-Pick-Hotel.git
```

Navigate to the project folder:

```bash
cd Pillow-Pick-Hotel
```

---

### 2. Set Up the Backend

Navigate to the backend folder:

```bash
cd backend
```

Install the dependencies:

```bash
npm install
```

Create a `.env` file in the backend folder:

```env
PORT=5000
DATABASE_URL=your_postgresql_connection_string
JWT_SECRET=your_jwt_secret
FRONTEND_URL=http://localhost:5173

GOOGLE_CLIENT_ID=your_google_client_id

PAYSTACK_SECRET_KEY=your_paystack_secret_key

CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
```

Replace the placeholder values with your actual credentials.

Start the backend development server:

```bash
npm run dev
```

The backend will run at:

```text
http://localhost:5000
```

---

### 3. Set Up the Frontend

Open another terminal and navigate to the frontend folder:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

The frontend will normally be available at:

```text
http://localhost:5173
```

---

## 🔐 Environment Variables

The application uses environment variables to configure external services and protect sensitive credentials.

| Variable | Description |
|---|---|
| `PORT` | Backend server port |
| `DATABASE_URL` | PostgreSQL connection URL |
| `JWT_SECRET` | Secret used for authentication tokens |
| `FRONTEND_URL` | Frontend application URL |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID |
| `PAYSTACK_SECRET_KEY` | Paystack API secret key |
| `CLOUD_NAME` | Cloudinary cloud name |
| `API_KEY` | Cloudinary API key |
| `API_SECRET` | Cloudinary API secret |

**Important:** Never commit your `.env` files, API keys, database credentials, or payment secrets to GitHub.

---

## 🔗 API Overview

The backend exposes REST API endpoints for the main application features.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/autho/register` | Register a user |
| POST | `/api/autho/login` | Login |
| POST | `/api/autho/google` | Google authentication |
| POST | `/api/autho/register-admin` | Register an admin |
| GET | `/api/autho/users` | Get users |
| GET | `/api/autho/users/:id` | Get a user by ID |
| PUT | `/api/autho/users/:id` | Update a user |
| DELETE | `/api/autho/users/:id` | Delete a user |

### Hotels

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/hotels` | Get all hotels |
| GET | `/api/hotels/:id` | Get hotel details |
| POST | `/api/hotels` | Add a hotel |
| PUT | `/api/hotels/:id` | Update a hotel |
| DELETE | `/api/hotels/:id` | Delete a hotel |

### Rooms

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/rooms` | Get all rooms |
| GET | `/api/rooms/:id` | Get room details |
| POST | `/api/rooms` | Add a room |
| PUT | `/api/rooms/:id` | Update a room |
| DELETE | `/api/rooms/:id` | Delete a room |

### Bookings

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/bookings` | Create a booking |
| GET | `/api/bookings` | Retrieve bookings |
| GET | `/api/bookings/:id` | Get booking details |
| DELETE | `/api/bookings/:id` | Delete a booking |

### Favourites

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/favourites` | Add a favourite |
| GET | `/api/favourites` | Retrieve favourites |
| GET | `/api/favourites/:id` | Get favourite details |
| DELETE | `/api/favourites/:id` | Remove a favourite |

### Reviews

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/reviews` | Add a review |
| GET | `/api/reviews` | Retrieve reviews |
| GET | `/api/reviews/:id` | Get review details |
| DELETE | `/api/reviews/:id` | Delete a review |

### Payments

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/payments` | Initiate a payment |
| GET | `/api/payments` | Retrieve payments |
| GET | `/api/payments/my-payments` | Retrieve current user's payments |
| GET | `/api/payments/verify` | Verify a payment |
| GET | `/api/payments/:id` | Retrieve payment details |

### Profiles

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/profile` | Create a profile |
| GET | `/api/profile/:id` | Retrieve a profile |
| PUT | `/api/profile/:id` | Update a profile |

### Hotel Images

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/hotelImage` | Upload hotel images |
| GET | `/api/hotelImage` | Retrieve hotel images |
| GET | `/api/hotelImage/:id` | Get image details |
| PUT | `/api/hotelImage/:id` | Update hotel images |
| DELETE | `/api/hotelImage/:id` | Delete hotel images |

---

## 🔑 Authentication & Authorization

Pillow-Pick-Hotel uses JWT authentication to manage protected access to application resources.

- Users authenticate using their credentials.
- Google authentication is supported.
- Protected endpoints require authentication.
- Admin functionality is restricted to authorized users.
- User profiles can be managed through the profile functionality.

---

## 💳 Payment Integration

The application integrates with **Paystack** to support payment processing.

The payment functionality includes:

- Initiating payments
- Processing payment requests
- Verifying transactions
- Retrieving payment records
- Retrieving user payment history

Payment configuration requires valid Paystack credentials stored in backend environment variables.

---

## ☁️ Deployment

The project is designed to be deployed using cloud hosting platforms.

### Frontend

The frontend can be deployed using platforms such as:

- Render

### Backend

The backend can be deployed using:

- Render

### Database

The application uses PostgreSQL and can be hosted through:

- Neon

### Image Storage

Hotel and room images can be managed through Cloudinary.

When deploying, ensure that the production frontend and backend URLs, database credentials, OAuth configuration, and payment configuration are correctly set.

---

## 🧪 Running the Application in Development

Run the frontend and backend separately in two terminal windows.

**Terminal 1 – Backend**

```bash
cd backend
npm install
npm run dev
```

**Terminal 2 – Frontend**

```bash
cd frontend
npm install
npm run dev
```

---

## 📈 Future Improvements

Potential improvements for the application include:

- Advanced accommodation search and filtering
- Improved booking availability management
- Enhanced responsive design
- More detailed admin analytics
- Improved payment status tracking
- Additional notification functionality
- Automated testing
- Improved security and validation

---

## 👩‍💻 Developer

**Nokuphiwa Shange**

Software Developer | Full-Stack Development

GitHub: [@nokuphiwa02](https://github.com/nokuphiwa02)

---

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome.

If you would like to contribute:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Push your branch.
6. Open a pull request.

---

## 📄 License

This project was developed for learning, development, and portfolio purposes.

---

⭐ If you find this project interesting, feel free to explore the repository and follow my development journey.
