# IGT × Expedia Interview Simulator

A full AI-powered mock interview simulator for IGT Solutions' Expedia International voice process.

## 🎙️ Features

- **5 Complete Rounds**: VNA/Versant, HR Round, Ops Role-Play, Typing Test, Email/Chat
- **Voice-First Design**: Large mic button, live speech transcription, auto-submit on stop
- **Round-Specific Formatting**: Each question type has its own visual format box
  - 🔊 Read Aloud passages (highlighted blockquotes)
  - 🔁 Repeat Sentence cards
  - ☎️ Role-Play banners with "live call" feel
  - ⌨️ Typing passages (auto-switches to text mode)
  - ✉️ Email scenarios (text mode)
- **Voice Analysis**: WPM pace, filler word detection, duration, word count
- **Live Feedback**: Score out of 10, grammar corrections, improved version, recruiter view
- **Selection Probability Meter**: Real-time based on your scores
- **Skill Breakdown**: Communication, Confidence, Grammar, Empathy, Professionalism

## 🚀 Deploy on GitHub Pages

1. Create a new GitHub repository
2. Upload `index.html` to the repo
3. Go to **Settings → Pages**
4. Set source to **Deploy from branch → main → / (root)**
5. Your app will be live at `https://yourusername.github.io/repo-name`

## 🌐 Or Deploy on Vercel

```bash
npx vercel --prod
```

Or drag the folder into [vercel.com/new](https://vercel.com/new)

## 💻 Run Locally

Just open `index.html` in Chrome or Edge.

> ⚠️ Voice recognition requires Chrome or Edge. Safari has limited support.

## 🎙️ Voice Requirements

- Allow microphone access when prompted
- Use Chrome or Edge for best voice recognition
- Speak clearly at 120-150 WPM for best scores
- The app auto-switches to text mode for Typing and Email rounds

## 📦 Stack

- Pure HTML/CSS/JavaScript — no dependencies, no build step
- Web Speech API for voice recognition
- Claude Sonnet 4 (claude-sonnet-4-20250514) for AI feedback
- Anthropic API for evaluation
