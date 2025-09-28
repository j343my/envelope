# 🎬 Animated Envelope

An interactive envelope animation with GIF generation, created with HTML, CSS and JavaScript.

## ✨ Features

- **Envelope Animation** : Flap opening and paper sliding out
- **Full Customization** : Colors, sizes, content
- **WYSIWYG Editor** : Rich content editing for the paper
- **GIF Generation** : Animation capture as GIF
- **Intuitive Interface** : Real-time controls

## 🎨 Customization

### Envelope
- **Colors** : Body, flap, borders, triangles
- **Size** : Adjustable width and height
- **Flap Letter** : Content, padding, visibility

### Paper
- **Rich Content** : HTML with titles, images, formatting
- **WYSIWYG Editor** : Font, color, alignment
- **Dynamic Size** : Adapts to content
- **Animation** : Progressive exit with zoom

## 🚀 Installation

### Prerequisites
- Node.js (version 14 or higher)
- npm

### Local Installation
```bash
# Clone the repository
git clone <your-repo>
cd enveloppe

# Install dependencies
npm install

# Start the server
npm start
```

The server will be accessible at `http://localhost:3000`

## 📁 Project Structure

```
enveloppe/
├── index.html          # Main page with all code
├── package.json        # npm configuration
├── server.js          # Express.js server
└── README.md          # Documentation
```

## 🎯 Usage

### Basic Animation
1. Click **"Open Envelope"** to start the animation
2. The flap opens and the paper slides out progressively
3. Click again to close the envelope

### Customization
- **Colors** : Use color pickers
- **Size** : Adjust with the slider
- **Content** : Click **"Edit Content"** for the WYSIWYG editor
- **Flap Letter** : Modify content and padding

### GIF Generation
1. Click **"🎬 Generate GIF"**
2. The animation is captured automatically
3. The GIF downloads (may take 30 seconds)

## 🛠️ Technologies Used

- **HTML5** : Structure and semantics
- **CSS3** : Animations, transitions, CSS variables
- **JavaScript ES6+** : Interactive logic
- **Node.js + Express** : Development server
- **html2canvas** : Screenshot capture for GIF
- **gif.js** : GIF generation
- **JSZip** : File compression

## 🎨 Customizable CSS Variables

```css
:root {
  --envelope-width: 320px;
  --envelope-height: 200px;
  --envelope-body-color: #b8e6b8;
  --envelope-flap-color: #a8d8a8;
  --envelope-border-color: #98c898;
  --paper-text-color: #333;
  --paper-text-size: 14px;
  --flap-letter-content: 'S';
  --flap-letter-padding: 10px;
}
```

## 🚀 Deployment

### Vercel (Recommended)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### Netlify
1. Connect your GitHub repository
2. Configure build: `npm start`
3. Deploy automatically

### Traditional Server
```bash
# Production build
npm run build

# Serve static files
```

## 🐛 Troubleshooting

### GIF Not Generating
- Check console for errors
- Reduce number of frames
- Increase timeout if necessary

### Choppy Animation
- Check browser performance
- Reduce GIF quality
- Close other tabs

### Server Issues
- Check that port 3000 is free
- Restart server: `Ctrl+C` then `npm start`

## 📝 License

This project is licensed under MIT. See the `LICENSE` file for more details.

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the project
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📞 Support

For any questions or issues:
- Open an issue on GitHub
- Check the documentation
- Check console logs

## 🎉 Upcoming Features

- [ ] MP4 export
- [ ] More envelope animations
- [ ] Predefined themes
- [ ] Direct social media sharing
- [ ] API for integration

---

**Created with ❤️ for beautiful envelope animations!**
