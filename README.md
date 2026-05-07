# Literature Review Tracker 📚

A modern, AI-powered literature review tracker for research papers. Track, annotate, search, filter, and export your academic papers with ease.

## ✨ Features

### 🔍 **Search & Filtering**
- Real-time search across titles, authors, journals, tags, and content
- Filter by reading status (To Read, Reading, Done, To Cite)
- Multi-tag filtering system
- Combined search + filter support

### 📥 **Export Formats**
- **JSON** - Full paper data with all sections and notes
- **CSV** - For Excel/Google Sheets analysis
- **BibTeX** - Direct import into LaTeX documents

### 💬 **Collaborative Notes**
- Add timestamped annotations to each paper
- Author attribution for each note
- View all notes chronologically
- Persistent storage with localStorage

### 🤖 **AI-Powered Analysis** (Optional)
- Auto-fill paper sections using Claude API
- Intelligent summarization and tagging
- Framework extraction

### 🎨 **Dark Theme Interface**
- Responsive two-column layout
- Color-coded tabs and sections
- Custom scrollbars
- Mobile-friendly design

### 💾 **Data Persistence**
- All papers and notes saved to browser localStorage
- No server required - works offline
- Easy data export and backup

## 🚀 Getting Started

### Prerequisites
- Node.js 18+ and npm

### Installation

```bash
# Clone the repository
git clone https://github.com/rilaxie-ux/Literature-Review.git
cd Literature-Review

# Install dependencies
npm install

# Start development server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

## 📦 Deployment

### GitHub Pages (Recommended)

```bash
# Configure your repo settings:
# Settings → Pages → Source: Deploy from branch → gh-pages
# Then push to main - GitHub Actions handles the rest!

git push origin main
```

Your app will be live at: `https://rilaxie-ux.github.io/Literature-Review/`

### Using CLI

```bash
npm run deploy
```

## 🤖 AI Features (Optional)

To enable AI-powered paper analysis:

1. Get API key from [Anthropic Console](https://console.anthropic.com)
2. Create `.env.local` file:
   ```
   VITE_ANTHROPIC_API_KEY=sk-ant-...
   ```
3. Add paper with abstract → Select "AI-Powered" mode → Paste abstract
4. Claude auto-fills all sections!

## 📖 Usage

### Add a Paper
1. Click "+ Add Paper" button
2. Choose mode:
   - **AI-Powered**: Paste abstract, let Claude auto-fill sections
   - **Manual Entry**: Fill in sections yourself
3. Save to library

### Search & Filter
- Use search box to find papers by keyword
- Click status badges to filter by reading status
- Click tags to filter by topic

### Export Data
- Click **JSON**, **CSV**, or **BibTeX** to export filtered papers
- Use for backup or analysis

### Add Notes
- Open a paper
- Scroll to "Notes & Annotations" section
- Add timestamped annotations
- Notes auto-save and persist

### Change Paper Status
- Select status dropdown in paper header
- Options: To Read, Reading, Done, To Cite

## 🛠️ Tech Stack

- **React 18** - UI framework
- **Vite** - Build tool
- **Anthropic Claude API** - AI analysis (optional)
- **GitHub Pages** - Hosting
- **GitHub Actions** - CI/CD

## 📝 Project Structure

```
Literature-Review/
├── src/
│   ├── App.jsx           # Main app component
│   └── main.jsx          # React entry point
├── index.html            # HTML template
├── vite.config.js        # Vite configuration
├── package.json          # Dependencies
└── .github/
    └── workflows/
        └── deploy.yml    # Auto-deployment workflow
```

## 🐛 Known Issues & Improvements

| Issue | Status | Fix |
|-------|--------|-----|
| AI generation requires API key | ⚠️ | Optional - manual entry works without it |
| Mobile sidebar overflow | 🟡 | Improved, can collapse sidebar |
| Notes sync across devices | ❌ | Use localStorage backup/restore |

## 🚧 Future Enhancements

- [ ] Backend sync with Firebase/Supabase for collaboration
- [ ] Light/dark theme toggle
- [ ] Advanced search with regex
- [ ] Paper recommendation engine
- [ ] Share libraries with team
- [ ] Full-text search indexing
- [ ] Citation graph visualization

## 📄 License

MIT License - see LICENSE file for details

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📧 Support

For issues or questions:
- Open a GitHub Issue
- Check existing discussions
- Email: contact info in profile

---

**Made with ❤️ for researchers and students**
