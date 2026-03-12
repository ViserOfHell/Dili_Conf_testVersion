# DiliConf - Anonymous Real-Time Chat 💬

Production-ready anonymous chat application built with Next.js, MongoDB, and Socket.IO.

## ✨ Features

- ✅ **Anonymous Chat** - No registration needed
- ✅ **Real-time Messaging** - Instant message delivery
- ✅ **Message Reactions** - Like and emoji reactions
- ✅ **Reply-to** - Reply to specific messages
- ✅ **GIF Search** - Find and share GIFs
- ✅ **Typing Indicators** - See who's typing
- ✅ **Message History** - 100+ messages persisted
- ✅ **Profanity Filter** - Auto-ban for violations
- ✅ **Mobile Friendly** - Responsive design
- ✅ **Dark Theme** - Easy on the eyes
- ✅ **Multi-language** - Multiple language support

## 🚀 Quick Start (Local)

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm run dev

# 3. Open browser
# http://localhost:3000
```

## 📦 Production Deployment (Vercel)

### Prerequisites
- GitHub account (code repository)
- Vercel account (free tier available)
- MongoDB Atlas account (free tier: 512MB)

### Step 1: Configure MongoDB

1. Go to [mongodb.com/cloud/atlas](https://mongodb.com/cloud/atlas)
2. Create free M0 cluster
3. Get connection string: `mongodb+srv://user:pass@cluster.mongodb.net/diliconf`

### Step 2: Push to GitHub
```bash
git add .
git commit -m "Ready for production"
git push origin main
```

### Step 3: Deploy to Vercel

1. Go to [vercel.com](https://vercel.com)
2. Click **"Add New"** → **"Project"**
3. Import your GitHub repository
4. Add environment variables:
   - Name: `MONGODB_URI`
   - Value: `your-mongodb-connection-string`
5. Click **"Deploy"**
6. Done! Your app is live 🎉

### Your Live URL
```
https://your-project-name.vercel.app
```

## 🔧 Environment Variables

Required for production:
```
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/diliconf
```

## 📊 Tech Stack

- **Frontend**: React 18, Next.js 14
- **Real-time**: Socket.IO (local), HTTP polling (production)
- **Database**: MongoDB Atlas
- **Hosting**: Vercel (serverless)
- **Styling**: CSS modules, responsive design

## 🏗️ Architecture

### Local Development
- WebSocket (Socket.IO) for real-time messaging
- Direct database connection
- Instant message delivery

### Production (Vercel)
- HTTP polling every 3 seconds (Vercel limitation)
- Serverless API functions
- MongoDB connection pooling
- Messages sync automatically

## 🔐 Security

- ✅ Profanity detection
- ✅ Automatic user banning
- ✅ Input validation
- ✅ CORS protection
- ✅ Timestamps tracking

## 📱 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Mobile browsers
- iOS Safari
- Chrome Mobile

## 📚 Project Structure

```
DiliConf/
├── pages/
│   ├── index.js           # Main chat UI
│   ├── api/
│   │   ├── socket.js      # WebSocket server
│   │   ├── messages.js    # Fetch messages API
│   │   └── action.js      # Like/react actions
│   ├── _app.js
│   └── _document.js
├── lib/
│   ├── mongodb.js         # DB connection
│   ├── models/
│   │   └── Message.js     # Message schema
│   ├── profanity-filter.js
│   └── translations.js
├── styles/
│   └── globals.css
├── public/                # Static assets
├── .env.local             # Environment variables
├── package.json
└── next.config.js
```

## 🚀 Performance

| Metric | Value |
|--------|-------|
| Build time | ~30 seconds |
| Page load | 1-2 seconds |
| DB query | <200ms |
| Message sync | 3 seconds (production) |
| Bundle size | 99.4 KB |

## 🔄 How It Works

### On Localhost (WebSocket)
```
Browser → Socket.IO → Server → MongoDB
```
Instant, real-time communication.

### On Vercel (Polling)
```
Browser → Poll /api/messages every 3s
Message → POST /api/action
Action → Saved to MongoDB
```
Messages sync every 3 seconds - perfect for production.

## 🐛 Troubleshooting

### "Messages not appearing"
- Refresh page (polls every 3s on production)
- Check MongoDB connection in Vercel settings

### "Build fails"
- Delete `.next/` folder locally
- Run `npm install` again
- Try `npm run build` locally first

### "Can't send messages"
- Check browser console (F12)
- Verify MongoDB URI in environment variables
- Ensure database is connected

## 📈 Scaling

For more users:
1. Upgrade MongoDB tier
2. Add caching (Redis)
3. Implement rate limiting
4. Optimize database indexes

## 📞 Support

- Review code in `pages/` directory
- Check `lib/mongodb.js` for DB connection
- See `lib/models/Message.js` for schema
- View logs in Vercel dashboard

## 📄 License

Open source - free to use and modify

---

**Status**: ✅ Production Ready
**Last Updated**: March 2026
**Deployment**: Vercel (Recommended)
**Database**: MongoDB Atlas
```

Create `.env.local`:
```
MONGODB_URI=mongodb://localhost:27017/diliconf
```

## Deploy to Vercel

```bash
# Push to GitHub
git add .
git commit -m "Deploy"
git push origin main

# Deploy
npm install -g vercel
vercel
```

**Add environment variable in Vercel:**
- Key: `MONGODB_URI`
- Value: Your MongoDB connection string

Done! 🚀

## Customization

**Colors** - `styles/globals.css`:
```css
:root {
  --primary-color: #2b5c47;
}
```

**Avatars** - `pages/index.js`:
```javascript
const avatarOptions = ['👤', '😎', ...];
```

**Message limit** - `pages/api/socket.js`:
```javascript
const MAX_HISTORY = 100;
```

## Tech Stack

Next.js 14 • React 18 • Socket.io • MongoDB • Vercel

## License

MIT
