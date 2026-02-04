# P2P File Share 📦

> Secure, fast, and private peer-to-peer file sharing using WebRTC technology

## 🌟 Features

- **End-to-End Encrypted** - Your files never touch our servers
- **Lightning Fast** - Direct peer connections with maximum speed
- **No Size Limits** - Share files of any size without restrictions
- **Real-time Transfers** - Live progress updates during file transfer
- **Room-based Sharing** - Create or join rooms to share with multiple people
- **Privacy First** - No tracking, no data storage, completely private

## 🚀 Quick Start

### Prerequisites

- Node.js (v16+)
- npm or yarn
- MongoDB (for backend)

### Installation

#### Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file in the Backend directory:

```env
PORT=5000
MONGO_URI=mongodb://localhost:27017/p2p-file-share
JWT_SECRET=your_jwt_secret_key_here
NODE_ENV=development
CLIENT_URL=http://localhost:5173
```

Start the backend server:

```bash
npm run dev
```

#### Frontend Setup

```bash
cd Frontend
npm install
```

Create a `.env` file in the Frontend directory:

```env
VITE_BACKEND_URL=http://localhost:5000
VITE_SIGNALING_URL=http://localhost:5000
```

Start the frontend development server:

```bash
npm run dev
```

The application will open at `http://localhost:5173`

## 📋 Project Structure

```
P2P-File-Share/
├── Backend/
│   ├── config/
│   │   └── db.js                 # MongoDB connection
│   ├── controllers/
│   │   └── authController.js     # Authentication logic
│   ├── middleware/
│   │   └── authMiddleware.js     # JWT verification
│   ├── models/
│   │   ├── User.js              # User schema
│   │   ├── Room.js              # Room schema
│   │   └── Transfer.js          # Transfer log schema
│   ├── routes/
│   │   ├── authRoute.js         # Auth endpoints
│   │   └── transferRoutes.js    # Transfer history endpoints
│   ├── server.js                 # Main server file
│   └── package.json
│
├── Frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Auth.jsx              # Login/Register page
│   │   │   ├── Dashboard.jsx         # Main file sharing interface
│   │   │   ├── Landing.jsx           # Home page
│   │   │   ├── History.jsx           # Transfer history
│   │   │   ├── Sender.jsx            # File upload component
│   │   │   ├── Receiver.jsx          # File download component
│   │   │   ├── UseFileShare.jsx      # WebRTC hook
│   │   │   └── ...other components
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── socket.js             # Socket.io client
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
```

## 🔧 Technologies Used

### Backend
- **Node.js & Express** - Server framework
- **MongoDB & Mongoose** - Database
- **Socket.io** - Real-time signaling for WebRTC
- **JWT** - Authentication
- **bcryptjs** - Password hashing

### Frontend
- **React 19** - UI framework
- **Vite** - Build tool
- **Tailwind CSS + DaisyUI** - Styling
- **Socket.io-client** - WebRTC signaling
- **React Router** - Navigation
- **Axios** - HTTP client
- **Lucide React** - Icons

## 🌐 How It Works

1. **User Registration/Login** - Create an account or sign in
2. **Create/Join Room** - Generate a room ID or join an existing one
3. **Connect Peers** - WebRTC establishes a direct connection
4. **Select File** - Choose a file from your device
5. **Transfer** - File transfers directly between peers (encrypted)
6. **History** - View all past transfers in the history section

### WebRTC Signaling Flow

```
Browser A                Server (Socket.io)              Browser B
   |                            |                           |
   |------ join-room ---------->|                           |
   |                            |<----- join-room ---------|
   |                            |                           |
   |<---- user-joined ---------|---- user-joined -------->|
   |                            |                           |
   |-- createOffer/setLocal -->|                           |
   |-------- offer ----------->|-------- offer --------->|
   |                            |                           |
   |                    |<------ answer -------|
   |<------- answer ----|                           |
   |                            |                           |
   |-- ice-candidate --------->|--- ice-candidate ------>|
   |<-- ice-candidate ---------|<-- ice-candidate ------|
   |                            |                           |
   |========= Direct P2P Connection Established ==========|
   |                                                       |
   |<===== File Transfer (WebRTC DataChannel) =====>|
```

## 🔐 Security Features

- **No Server Storage** - Files transfer directly peer-to-peer
- **JWT Authentication** - Secure token-based authentication
- **Password Hashing** - bcryptjs for secure password storage
- **CORS Protection** - Configured CORS policies
- **Room Capacity Limits** - Maximum 2 users per room
- **Token Verification** - Middleware to verify JWT tokens

## 📝 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login

### Transfer History
- `GET /api/transfers/:userId` - Get user's transfer history (paginated)
- `POST /api/transfers` - Log a file transfer
- `GET /api/transfers/:transferId/summary` - Get transfer details

## 🚀 Deployment

### Deploy to Production

#### Backend (Heroku/Railway/Render)
```bash
git push heroku main
```

#### Frontend (Vercel/Netlify)
```bash
npm run build
npm run preview
```

### Environment Variables for Production

**Backend:**
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_secret_key
NODE_ENV=production
CLIENT_URL=https://yourdomain.com
```

**Frontend:**
```env
VITE_BACKEND_URL=https://your-backend.com
VITE_SIGNALING_URL=https://your-backend.com
```

## 📊 Database Schema

### User
```javascript
{
  username: String (unique),
  email: String (required),
  password: String (hashed),
  friends: Array,
  createdAt: Date
}
```

### Transfer Log
```javascript
{
  userId: String,
  filename: String,
  size: Number,
  roomId: String,
  direction: "sent" | "received",
  status: "success" | "failed",
  peerName: String,
  timestamp: Date
}
```

## 🐛 Troubleshooting

### Connection Issues
- Ensure both peers are in the same room
- Check if STUN server is accessible (Google's public STUN)
- Verify Socket.io connection in browser console

### File Transfer Fails
- Check browser console for WebRTC errors
- Ensure adequate network bandwidth
- Verify that the peer connection is established

### Authentication Errors
- Clear browser localStorage and cookies
- Verify JWT secret matches between frontend and backend
- Check token expiration (7 days by default)

## 📈 Performance Optimization

- **Chunked File Transfer** - Files split into 16KB chunks
- **Buffered Amount Check** - Prevents memory overflow
- **Lazy Loading** - History pagination (20 items per page)
- **Compression Ready** - Can be extended with gzip compression

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License - see the LICENSE file for details.

## 🙏 Acknowledgments

- WebRTC for peer-to-peer communication
- Socket.io for real-time signaling
- Google's STUN servers for NAT traversal
- React and Vite community
- Tailwind CSS and DaisyUI for styling

## 📧 Support

For support, email us at support@p2pfileshare.com or open an issue on GitHub.

---

**Made with ❤️ for secure file sharing**
