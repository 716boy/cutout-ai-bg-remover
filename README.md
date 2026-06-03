# CUTOUT.AI — Browser Background Remover

A blazing-fast, privacy-first AI background removal tool that runs 100% in your browser. No servers, no uploads, no tracking — just pure client-side magic.


https://cutout-ai-bg-remover.web.app



## ✨ Features

- **🚀 Pure Client-Side Processing** — All computation happens in your browser using Transformers.js
- **🔒 100% Private** — Your images never leave your device
- **⚡ Fast & Efficient** — GPU-accelerated inference with WebGL
- **🎨 Customizable Backgrounds** — Transparent, solid colors, or custom picker
- **📥 Drag & Drop Interface** — Simple, intuitive UX
- **🎬 Real-time Preview** — See results instantly
- **💾 Easy Export** — Download PNG with transparency

## 🔧 Tech Stack

- **[Transformers.js](https://xenova.github.io/transformers.js/)** — Run Hugging Face transformers in the browser
- **[RMBG-1.4](https://huggingface.co/briaai/RMBG-1.4)** — State-of-the-art background removal model
- **Vanilla JavaScript** — No frameworks, pure ES6 modules
- **Canvas API** — Client-side image processing
- **Modern CSS** — Smooth animations and responsive design

## 🚀 Getting Started

### Option 1: Online
Simply open the application in your browser. The model (~40MB) will download on first use and be cached locally.

### Option 2: Local Development
```bash
# Clone the repository
git clone https://github.com/716boy/cutout-ai-bg-remover.git
cd cutout-ai-bg-remover

# Serve with any HTTP server
python -m http.server 8000
# or
npx http-server

# Open http://localhost:8000 in your browser
```

## 💻 How It Works

1. **Upload/Drag** — Drop an image onto the canvas
2. **Load Model** — First run loads RMBG-1.4 (~40MB, cached after)
3. **Process** — AI removes background in real-time
4. **Customize** — Choose transparent or any background color
5. **Download** — Export as PNG with transparency

## 📊 What Happens Behind the Scenes

```
Image Upload
    ↓
Load Transformers.js Model (cached)
    ↓
Preprocess Image (1024x1024)
    ↓
Run RMBG-1.4 Inference
    ↓
Generate Alpha Mask
    ↓
Apply Mask to Original
    ↓
Render with Selected Background
    ↓
Download PNG
```

## ⚙️ Performance

- **First Load**: ~10-30s (downloads & caches model)
- **Subsequent**: 2-5s per image
- **Model Size**: ~40MB (browser cached)
- **Memory**: Optimized for modern browsers

## 🌐 Browser Support

- ✅ Chrome/Chromium 90+
- ✅ Firefox 88+
- ✅ Safari 15+
- ✅ Edge 90+

*Requires WebGL support and at least 2GB available memory*

## 📁 Project Structure

```
├── index.html          # Main application file
├── README.md          # This file
└── (no external dependencies)
```

## 🎯 Features in Detail

### Background Options
- **Transparent** — Perfect for overlaying on other images
- **White** — Professional document look
- **Black** — High contrast
- **Custom Color** — Pick any color using the built-in picker

### Smart UI
- Progress tracking with real-time status
- Drag & drop support
- Click to browse files
- Statistics dashboard
- Error handling with helpful messages

## 🔐 Privacy & Security

✅ **Zero Data Collection** — No analytics, no tracking
✅ **No Server Uploads** — All processing happens locally
✅ **Open Source** — Code is transparent and auditable
✅ **Browser Cache** — Model cached locally, not re-downloaded

## 🤝 Built With

- Model: [RMBG-1.4](https://huggingface.co/briaai/RMBG-1.4) by BriaAI
- Framework: [Transformers.js](https://xenova.github.io/transformers.js/) by Xenova
- UI: Custom vanilla CSS + JavaScript

## 📝 License

This project is provided as-is for educational and commercial use. See LICENSE file for details.

## 🐛 Troubleshooting

### "Model Download Failed"
- Check your internet connection
- Clear browser cache and refresh
- Try a different browser
- Check browser console for detailed errors

### "Processing Fails"
- Ensure image format is JPG, PNG, or WEBP
- Try a smaller image
- Check browser has enough memory available
- Clear browser cache

### "Slow Performance"
- This is normal on first load (model download)
- Subsequent images should be faster
- Check browser console for warnings
- Ensure GPU acceleration is enabled

## 🚀 Future Roadmap

- [ ] Batch processing multiple images
- [ ] Advanced settings (quality, precision)
- [ ] Video background removal
- [ ] Mobile app version
- [ ] API endpoint option

## 📞 Support

For issues, feature requests, or questions:
- Open an issue on GitHub
- Check existing issues for solutions
- Review browser console for error details

---

**Made with ❤️ for privacy-conscious developers and creators.**
