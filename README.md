# 🎬 Cinematic Video Generator

A stunning web application that transforms text descriptions into cinematic videos using AI. Built with modern web technologies and powered by Replicate's advanced text-to-video models.

## ✨ Features

- 🌍 **Bilingual Interface** - Full support for Arabic and English with RTL/LTR layouts
- 🎨 **Premium Design** - Modern glassmorphism UI with cinematic gradients and smooth animations
- 🤖 **AI-Powered** - Integration with Replicate's LTX Video model for high-quality generation
- 📊 **Real-time Progress** - Live status updates with animated progress tracking
- 🎬 **Customizable Settings**:
  - Video style (Realistic, Animated, Cinematic)
  - Duration control (5-30 seconds)
  - Aspect ratio (16:9, 9:16, 1:1)
  - Resolution (720p, 1080p)
- 💾 **Local Storage** - Secure API key storage and preference management
- 📱 **Responsive** - Works beautifully on desktop, tablet, and mobile devices
- 🎥 **Video Preview** - Built-in player with download functionality

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Replicate API key ([Get one here](https://replicate.com/account))

### Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. That's it! No build process required.

### Setup API Key

1. Click on "⚙️ إعدادات API" / "⚙️ API Settings"
2. Enter your Replicate API key
3. Click "💾 حفظ المفتاح" / "💾 Save Key"

Your API key is stored securely in your browser's local storage.

## 📖 Usage

1. **Enter Description**: Write a detailed description of the video you want to create
   - Example: "A serene sunset over a mountain lake, with birds flying across the sky and gentle ripples on the water"
   - Minimum 10 characters, maximum 500 characters

2. **Configure Settings** (optional):
   - Choose video style (Realistic/Animated/Cinematic)
   - Select duration (5-30 seconds)
   - Pick aspect ratio
   - Choose resolution

3. **Generate**: Click "توليد الفيديو" / "Generate Video"

4. **Wait**: Watch the progress bar as your video is being generated

5. **Preview & Download**: Once complete, preview your video and download it

## 🎨 Design Philosophy

This application follows modern web design principles:

- **Cinematic Aesthetics** - Purple-to-blue gradients with golden accents
- **Glassmorphism** - Translucent cards with backdrop blur effects
- **Micro-interactions** - Smooth hover effects and transitions
- **Dark Mode First** - Optimized for comfortable viewing
- **Accessibility** - Proper ARIA labels and semantic HTML

## 🛠️ Technical Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom properties, Grid, Flexbox, animations
- **Vanilla JavaScript** - No frameworks, pure ES6+
- **Replicate API** - LTX Video model for video generation
- **Google Fonts** - Cairo (Arabic) and Inter (Latin)

## 🔧 Configuration

### Supported Models

Currently using: **LTX Video** (`fofr/ltx-video`)
- High-quality cinematic output
- Customizable duration and aspect ratio
- Fast generation times

### API Integration

The app communicates with Replicate's API:
```javascript
POST https://api.replicate.com/v1/predictions
GET https://api.replicate.com/v1/predictions/{id}
```

## 🐛 Troubleshooting

### "Please enter your API key first"
- Make sure you've saved a valid Replicate API key in the settings

### "Description is too short"
- Enter at least 10 characters describing your desired video

### "Error occurred during generation"
- Check your internet connection
- Verify your API key is correct and has credits
- Ensure Replicate services are operational

### Video not playing
- Try downloading the video and playing it locally
- Check browser console for errors

## 🔐 Privacy & Security

- **Local Storage Only** - Your API key never leaves your browser
- **No Server** - All processing happens client-side
- **HTTPS Only** - API calls use secure connections

## 📝 License

This project is open source and available for educational purposes.

## 🙏 Acknowledgments

- Powered by [Replicate](https://replicate.com)
- Fonts from [Google Fonts](https://fonts.google.com)
- Icons: Native emoji characters

## 📧 Support

For questions or issues:
1. Check the troubleshooting section
2. Review [Replicate's documentation](https://replicate.com/docs)
3. Ensure your API key has sufficient credits

---

**Built with ❤️ for content creators and AI enthusiasts**
