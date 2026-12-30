# Campaign CSV Dashboard

**Live deployment:** https://campaign-dashboard-drab.vercel.app

A **Next.js full-stack application** that:

- ✅ Runs on your server (keeps the Anthropic API key secure)
- ✅ Processes **250 names per batch** (5× larger batches than the original 50-per-call version)
- ✅ Handles CSV uploads, Indic-name transliteration and file splitting
- ✅ Deploys to Vercel

---

## Quick Start (Local Development)

### 1. Prerequisites
- Node.js 18+ installed
- Anthropic API key

### 2. Setup
```bash
# Navigate to the project folder
cd campaign-dashboard

# Install dependencies
npm install

# Create .env.local file with your API key
echo "ANTHROPIC_API_KEY=sk-ant-..." > .env.local
```

### 3. Run Locally
```bash
npm run dev
```
Open http://localhost:3000 in your browser. You'll see the dashboard immediately.

### 4. Test It
- Upload your CSV (must have a "Numbers" column)
- Enable "Transliterate names"
- Select a name column and language (Hindi, Tamil, etc.)
- Click Process
- Download the results

Transliteration uses **250 names per API call**, so it is 5× faster than the original 50-per-call setup.

---

## How It Works (Architecture)

```
Frontend (React) → Backend API Route → Claude API
- Fast: 250 names per batch = fewer calls
- Secure: API key only on server
- Scalable: can add caching, logging, etc.
```

---

## File Structure

```
campaign-dashboard/
├── app/
│   ├── api/
│   │   └── transliterate/
│   │       └── route.js          # Backend transliteration logic
│   ├── page.jsx                  # Frontend dashboard component
│   ├── page.module.css           # Styling
│   ├── layout.jsx                # Root HTML layout
├── package.json
├── next.config.js
└── README.md
```

---

## Tweaking Settings

### Faster transliteration?
In `app/api/transliterate/route.js`, change `BATCH_SIZE`:
```javascript
const BATCH_SIZE = 300; // Increase from 250 to 300
```
Higher = faster but more tokens per call.

### Add more languages?
In `app/page.jsx`, modify the languages array:
```javascript
const languages = ['Hindi', 'Tamil', 'Telugu', 'Kannada', 'Malayalam', 'Marathi'];
```

### Change default rows per file?
In `app/page.jsx`:
```javascript
const [rowsPerFile, setRowsPerFile] = useState(2000);
```

---

## Troubleshooting

### "API key not configured" error
Make sure your `.env.local` file (or Vercel environment variables) has `ANTHROPIC_API_KEY=sk-ant-...`

### CSV parsing fails
Ensure your CSV:
1. Has a "Numbers" column (case-sensitive)
2. Uses commas as delimiters (not semicolons)
3. Doesn't have weird quotes or special characters in headers

### Transliteration returns garbage
This happens with:
- Non-English names (the API expects English-script input)
- Very short names or abbreviations
- Names with numbers or symbols
