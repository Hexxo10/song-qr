# 💕 Romantic Audio Message Website

A beautiful, romantic website that generates QR codes for special audio messages. Create a heartfelt surprise for someone special!

## ✨ Features

- 🎵 Upload audio messages (MP3, WAV, M4A, OGG)
- 💌 Customize your romantic message text
- 📱 Generate beautiful QR codes
- 🌹 Elegant, mobile-responsive romantic design
- ✨ Floating hearts and sparkle animations
- 🎨 Soft pink/cream/sunset color palette
- 🔊 Auto-play support with fallback manual play button
- 💗 Heartbeat animations and smooth transitions

## 🚀 Quick Start

### Prerequisites

- Node.js 14+ installed
- npm or yarn package manager

### Local Installation

1. **Install dependencies:**
```bash
npm install
```

2. **Start the server:**
```bash
npm start
```

3. **Open your browser:**
```
http://localhost:3000
```

### Development Mode

For auto-reload during development:
```bash
npm run dev
```

## 📖 How to Use

### Creating a Message

1. Visit the homepage
2. Click "Choose Audio File" and select your audio message
3. (Optional) Customize the romantic message text
4. Click "Generate QR Code 💕"
5. Download the QR code or copy the link
6. Share it with someone special!

### Viewing a Message

1. Scan the QR code or open the link
2. See the beautiful romantic message
3. Audio will auto-play (or tap the play button if blocked)
4. Enjoy the heartfelt moment 💗

## 🌐 Deployment

### Deploy to Render

1. Create account at [render.com](https://render.com)
2. Click "New +" → "Web Service"
3. Connect your GitHub repository
4. Configure:
   - **Name:** romantic-audio-message
   - **Environment:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Environment Variables:**
     - `BASE_URL`: Your Render URL (e.g., `https://your-app.onrender.com`)
5. Click "Create Web Service"

### Deploy to Vercel

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Deploy:
```bash
vercel
```

3. Follow prompts and set environment variable:
   - `BASE_URL`: Your Vercel URL

**Note:** For Vercel, you'll need to configure file storage differently as it's serverless. Consider using cloud storage (AWS S3, Cloudinary) for production.

### Deploy to Heroku

1. Install Heroku CLI
2. Login:
```bash
heroku login
```

3. Create app:
```bash
heroku create romantic-audio-message
```

4. Set environment variable:
```bash
heroku config:set BASE_URL=https://your-app.herokuapp.com
```

5. Deploy:
```bash
git push heroku main
```

## 🎨 Customization

### Change Colors

Edit the CSS variables in `public/index.html` and `public/message.html`:

```css
:root {
  --cream: #FFF8F0;
  --blush: #FFE5E5;
  --rose: #FFB6C1;
  --deep-rose: #FF69B4;
  /* Add your custom colors */
}
```

### Change Fonts

Replace Google Fonts links in the `<head>` section:

```html
<link href="https://fonts.googleapis.com/css2?family=Your+Font&display=swap" rel="stylesheet">
```

### Default Message

Edit in `server.js`:

```javascript
const customMessage = req.body.message || "Your custom default message here";
```

## 📁 Project Structure

```
romantic-audio-message/
├── server.js              # Express backend
├── package.json          # Dependencies
├── public/
│   ├── index.html        # Upload page
│   ├── message.html      # Romantic landing page
│   └── uploads/          # Audio files storage
└── README.md
```

## 🔒 Security Notes

### For Production:

1. **Add file size limits** (already set to 50MB)
2. **Implement authentication** if needed
3. **Use a database** instead of in-memory storage:
   - MongoDB, PostgreSQL, or Firebase
4. **Use cloud storage** for audio files:
   - AWS S3, Google Cloud Storage, or Cloudinary
5. **Add rate limiting** to prevent abuse
6. **Enable HTTPS** (automatic on most platforms)

### Example Database Integration (MongoDB):

```javascript
// Install: npm install mongoose

const mongoose = require('mongoose');

const MessageSchema = new mongoose.Schema({
  messageId: String,
  audioPath: String,
  message: String,
  createdAt: Date
});

const Message = mongoose.model('Message', MessageSchema);

// Save message
await Message.create({
  messageId: uniqueId,
  audioPath: audioPath,
  message: customMessage,
  createdAt: new Date()
});
```

## 🎵 Supported Audio Formats

- MP3 (.mp3)
- WAV (.wav)
- M4A (.m4a)
- OGG (.ogg)

## 🌟 Browser Compatibility

- ✅ Chrome/Edge (full support)
- ✅ Safari (full support)
- ✅ Firefox (full support)
- ✅ Mobile browsers (iOS Safari, Chrome)

**Note:** Autoplay policies vary by browser. On mobile, users may need to tap the play button.

## 💝 Design Philosophy

This project focuses on:
- **Elegance over complexity**
- **Emotional connection through design**
- **Soft, romantic aesthetics**
- **Smooth animations and transitions**
- **Mobile-first responsive design**

## 🐛 Troubleshooting

### Audio doesn't play automatically
- This is normal browser behavior for security
- Users will see a "Tap to hear" button
- Audio will play after user interaction

### QR code doesn't generate
- Check browser console for errors
- Ensure file upload was successful
- Verify QR library is loaded

### File upload fails
- Check file size (must be under 50MB)
- Verify file format is supported
- Check server logs for errors

## 📝 License

MIT License - feel free to use for personal or commercial projects!

## 💌 Credits

Created with love for creating love ✨

Fonts: Cormorant Garamond, Crimson Text, Playfair Display
QR Code: qrcode.js library

---

**Made with 💗 to help you create special moments**
