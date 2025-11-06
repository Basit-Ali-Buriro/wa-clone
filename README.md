# WhatsApp Clone - Full Stack Real-Time Chat Application

A feature-rich, full-stack WhatsApp clone built with the MERN stack (MongoDB, Express, React, Node.js) featuring real-time messaging, voice/video calls, AI-powered features, and a responsive design.

## 🚀 Features

### 💬 Real-Time Messaging
- Instant message delivery with Socket.IO
- Message reactions (6 emoji options)
- Reply to messages
- Forward messages to multiple conversations
- Edit and delete messages
- Media sharing (images, videos, audio, files)
- Typing indicators
- Read receipts with blue checkmarks
- Message search functionality

### 📞 Voice & Video Calls
- WebRTC-based peer-to-peer audio/video calls
- Call history with status tracking (completed, missed, rejected)
- Call duration tracking
- Call notifications with ringtone
- In-chat call history display (like WhatsApp)
- Support for both voice and video calls

### 👥 Group Chat
- Create group conversations
- Add/remove participants
- Change group admin
- Rename groups
- Group avatar upload
- Group settings management

### 🤖 AI-Powered Features
- Smart message suggestions using Google Gemini AI
- Auto-reply with AI-generated responses
- AI chat assistant for queries
- Context-aware suggestions

### 👤 User Management
- User registration and authentication
- JWT-based secure authentication with HTTP-only cookies
- Profile management with avatar upload
- User search functionality
- Online/offline status indicators
- User profile modal with bio and contact info

### 🎨 UI/UX
- Responsive design (mobile, tablet, desktop)
- WhatsApp-like interface
- Dark theme support
- Modal-based UI components using React Portal
- Smooth animations and transitions
- Toast notifications for user feedback

### 🔒 Security
- JWT authentication with HTTP-only cookies
- Protected API routes with middleware
- Input validation and sanitization
- Secure file uploads with Cloudinary
- CORS configuration for cross-origin requests

## 🛠️ Tech Stack

### Frontend
- **React 18** - UI library
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Utility-first styling
- **Socket.IO Client** - Real-time communication
- **Axios** - HTTP client with interceptors
- **React Router DOM** - Client-side routing
- **React Hot Toast** - Toast notifications
- **Lucide React** - Icon library
- **WebRTC** - Peer-to-peer video/audio calls

### Backend
- **Node.js** - Runtime environment
- **Express 5** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB ODM
- **Socket.IO** - Real-time bidirectional communication
- **JWT** - JSON Web Tokens for authentication
- **Bcrypt** - Password hashing
- **Cloudinary** - Media storage and CDN
- **Multer** - File upload handling
- **Google Generative AI (Gemini)** - AI features
- **Cookie Parser** - Cookie handling
- **CORS** - Cross-origin resource sharing

## 📁 Project Structure

```
wa-clone/
├── backend/
│   ├── config/
│   │   ├── cloudinary.js      # Cloudinary configuration
│   │   ├── db.js               # MongoDB connection
│   │   └── gemini.js           # Google Gemini AI setup
│   ├── controllers/
│   │   ├── aiControllers.js    # AI feature logic
│   │   ├── authControllers.js  # Authentication logic
│   │   ├── conversationControllers.js
│   │   └── messageControllers.js
│   ├── middleware/
│   │   ├── authMiddleware.js   # JWT verification
│   │   └── upload.js           # Multer file upload
│   ├── models/
│   │   ├── Call.js             # Call schema
│   │   ├── Conversation.js     # Conversation schema
│   │   ├── Message.js          # Message schema with callInfo
│   │   └── User.js             # User schema
│   ├── routes/
│   │   ├── aiRoutes.js
│   │   ├── authRoutes.js
│   │   ├── callRoutes.js
│   │   ├── conversationRoutes.js
│   │   ├── messageRoutes.js
│   │   └── userRoutes.js
│   ├── socket/
│   │   ├── callHandlers.js     # WebRTC signaling
│   │   ├── index.js            # Socket.IO setup
│   │   └── messageHandlers.js  # Real-time messaging
│   ├── package.json
│   └── server.js               # Entry point
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── ai/             # AI components
│   │   │   ├── auth/           # Login/Register forms
│   │   │   ├── calls/          # Call UI components
│   │   │   ├── chat/           # Chat area components
│   │   │   ├── common/         # Reusable components
│   │   │   ├── conversations/  # Conversation list
│   │   │   └── layout/         # App layout
│   │   ├── context/
│   │   │   ├── AuthContext.jsx
│   │   │   ├── CallContext.jsx
│   │   │   ├── ChatContext.jsx
│   │   │   └── SocketContext.jsx
│   │   ├── hooks/
│   │   │   ├── useAuth.js
│   │   │   ├── useChat.js
│   │   │   ├── useMediaUpload.js
│   │   │   ├── useSocket.js
│   │   │   └── useWebRTC.js
│   │   ├── pages/
│   │   │   ├── Chat.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── NotFound.jsx
│   │   │   └── Register.jsx
│   │   ├── services/
│   │   │   ├── api.js          # Axios instance & API calls
│   │   │   ├── socket.js       # Socket.IO client setup
│   │   │   └── webrtc.js       # WebRTC service
│   │   ├── utils/
│   │   │   ├── constants.js
│   │   │   └── helpers.js
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## 🚦 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- MongoDB (local or MongoDB Atlas)
- Cloudinary account (for media storage)
- Google Gemini API key (for AI features)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd wa-clone
   ```

2. **Install Backend Dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install Frontend Dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Environment Variables**

   Create a `.env` file in the `backend` directory:
   ```env
   # Server
   PORT=5000
   NODE_ENV=development

   # Database
   MONGODB_URI=mongodb://localhost:27017/whatsapp-clone
   # Or for MongoDB Atlas:
   # MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/whatsapp-clone

   # JWT
   JWT_SECRET=your-super-secret-jwt-key-change-this-in-production

   # Cloudinary
   CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
   CLOUDINARY_API_KEY=your-cloudinary-api-key
   CLOUDINARY_API_SECRET=your-cloudinary-api-secret

   # Google Gemini AI
   GEMINI_API_KEY=your-google-gemini-api-key

   # CORS
   CORS_ORIGIN=http://localhost:5173
   ```

   Create a `.env` file in the `frontend` directory:
   ```env
   VITE_API_URL=http://localhost:5000
   VITE_SOCKET_URL=http://localhost:5000
   ```

### Running the Application

1. **Start MongoDB** (if running locally)
   ```bash
   mongod
   ```

2. **Start Backend Server**
   ```bash
   cd backend
   npm run dev
   ```
   Backend will run on `http://localhost:5000`

3. **Start Frontend Development Server**
   ```bash
   cd frontend
   npm run dev
   ```
   Frontend will run on `http://localhost:5173`

4. **Open your browser**
   Navigate to `http://localhost:5173`

## 📖 API Documentation

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user

### Users
- `GET /api/users/search?query=` - Search users
- `GET /api/users/:userId` - Get user profile
- `PUT /api/users/profile` - Update user profile (with avatar upload)

### Conversations
- `GET /api/conversations` - Get all conversations
- `POST /api/conversations` - Create 1-on-1 conversation
- `POST /api/conversations/group` - Create group conversation
- `DELETE /api/conversations/:id` - Delete conversation
- `POST /api/conversations/group/:id/add` - Add participants
- `POST /api/conversations/group/:id/remove` - Remove participants
- `PUT /api/conversations/group/:id/change-admin` - Change admin
- `PUT /api/conversations/group/:id/rename` - Rename group
- `PUT /api/conversations/group/:id/avatar` - Update group avatar

### Messages
- `GET /api/messages/:conversationId` - Get messages
- `POST /api/messages` - Send message (with media upload)
- `PUT /api/messages/:id` - Edit message
- `DELETE /api/messages/:id` - Delete message
- `POST /api/messages/:id/react` - Add/remove reaction
- `POST /api/messages/:id/forward` - Forward message

### Calls
- `GET /api/calls/history` - Get call history
- `GET /api/calls/stats` - Get call statistics
- `DELETE /api/calls/:id` - Delete call record

### AI Features
- `POST /api/ai/suggest` - Get smart suggestions
- `POST /api/ai/auto-reply` - Generate auto-reply
- `POST /api/ai/chat` - Chat with AI assistant
- `GET /api/ai/settings` - Get AI settings
- `PUT /api/ai/settings` - Update AI settings

## 🔌 Socket Events

### Messaging
- `send-message` - Send a message
- `new-message` - Receive new message
- `new-message-broadcast` - Broadcast to all participants
- `typing` - User is typing
- `stop-typing` - User stopped typing

### Calls
- `call:initiate` - Start a call
- `call:incoming` - Receive incoming call
- `call:accept` - Accept a call
- `call:reject` - Reject a call
- `call:end` - End active call
- `call:ended` - Call ended event
- `call:no-answer` - Call not answered
- `call:missed` - Missed call notification

### WebRTC Signaling
- `webrtc:offer` - Send WebRTC offer
- `webrtc:answer` - Send WebRTC answer
- `webrtc:ice-candidate` - Exchange ICE candidates

## 🎯 Key Features Implementation

### Call History in Chat
- Calls are automatically saved as special messages in conversations
- Display shows call type (voice/video), status (completed/missed/rejected), and duration
- Color-coded icons (green for completed, red for missed, gray for cancelled)
- Matches WhatsApp's call history UI

### Optimistic UI Updates
- Reactions appear instantly before server confirmation
- Smooth user experience with immediate feedback

### Avatar Cache Busting
- Timestamp query parameters force browser to reload updated avatars
- Ensures profile pictures update immediately

### React Portal for Modals
- All modals rendered at body level for proper z-index layering
- Center positioning across entire viewport

### Responsive Design
- Mobile-first approach with Tailwind breakpoints
- Collapsible sidebar for mobile devices
- Touch-friendly UI elements

## 🔧 Development

### Available Scripts

**Backend:**
- `npm run dev` - Start with nodemon (auto-reload)
- `npm start` - Start production server

**Frontend:**
- `npm run dev` - Start Vite dev server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## 🚀 Deployment

### Backend (Vercel/Railway/Render)
1. Set environment variables in platform dashboard
2. Deploy from GitHub repository
3. Update CORS_ORIGIN to frontend URL

### Frontend (Vercel/Netlify)
1. Build command: `npm run build`
2. Output directory: `dist`
3. Set VITE_API_URL and VITE_SOCKET_URL environment variables

### Database (MongoDB Atlas)
1. Create cluster on MongoDB Atlas
2. Whitelist deployment server IP
3. Update MONGODB_URI in backend environment variables

### Media Storage (Cloudinary)
- Already configured for cloud storage
- No additional setup needed for deployment

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- WhatsApp for UI/UX inspiration
- Socket.IO for real-time capabilities
- Google Gemini AI for intelligent features
- Cloudinary for media management
- The MERN stack community

## 📧 Contact

For questions or support, please open an issue in the repository.

---

**Built with ❤️ using the MERN Stack**
