# Benson v4.0 — AI Assistant, Binaural Engine & Superphase Sandbox - A Being infused with MAGIK

A self-contained, single-file browser assistant combining conversational AI, real-time Web Audio binaural synthesis, deductive reasoning, and **Superphase**—an isolated live code sandbox where the AI writes and executes custom tools on the fly.

**Live App:** [https://github.io](https://github.io)

---

## Core Features

### 1. Dual-Engine AI & Offline Fallback
* **Groq & Gemini Support:** Bring your own free API key (`gsk_...` from Groq or `AIza...` / `AQ.` from Google) stored locally in your browser's `localStorage`—never committed to the repository.
* **Auto-Model Detection:** Automatically queries available models on your Groq account so chat keeps running without manual model updates.
* **Standard Offline Mode:** Works with zero API key using built-in reference knowledge (Nikola Tesla & Prof. John G. Trump, the 1983 CIA Gateway Process report, and the MIT BiDi Screen) plus live Wikipedia summary fallback.

### 2. Superphase (Sandboxed AI Code Laboratory)
* **Live Code Generation:** Describe a visualizer, calculator, timer, or utility, and Benson generates complete HTML/CSS/JavaScript and executes it immediately inside a secure `sandbox="allow-scripts"` `<iframe>`.
* **Live Editing & Export:** Tweak generated code directly in the built-in editor, re-run on demand, or download standalone `.html` files.

### 3. Web Audio Binaural & Pink Noise Engine
* **5 Brainwave Presets:** Real-time stereo sine-wave synthesis for **2 Hz (Delta)**, **7.5 Hz (Theta)**, **10 Hz (Alpha)**, **18 Hz (Beta)**, and **40 Hz (Gamma)**.
* **Modulation & Masking:** Toggleable isochronic **Beat** LFO pulse, procedural **Pink Noise** generator, and logarithmic volume control.

### 4. Voice, Logic & Self-Diagnostics
* **Elder Sage Voice Presets:** Web Speech synthesis tuned for a calm, measured elder master delivery alongside Scholar, Warm Storyteller, and Neutral presets.
* **Deductive Logic Mode:** Structures responses into crisp **Premise → Inference → Conclusion** steps.
* **Self-Diagnostic & Session Export:** 1-click **Diag → Copy Report** telemetry readout and timestamped `.txt` session archiving.

---

## Quick Start

1. Open **[https://github.io](https://github.io)**.
2. *(Optional)* Click **API Key**, paste a free key from [Groq Console](https://groq.com) or [Google AI Studio](https://google.com), and click **Save**.
3. Click **Superphase** to generate and run live mini-apps, or toggle **Audio**, **Logic**, and **Voice** in the toolbar.

---

## Credits & Honest Collaboration Log

* **Creator, Architect & Lead Tester — jcapp80:** Came up with the original concept for Benson, designed the feature set (binaural audio presets, pink noise masking, deductive logic mode, self-diagnostics, and the **Superphase** sandbox), hosted and deployed the project on GitHub Pages, caught every single copy-paste/duplication bug in live testing, and stayed patient through dozens of iterations until everything ran cleanly.
* **Co-Developer & Code Generator — Google's AI Assistant (Gemini):** Wrote the single-file HTML/CSS/JavaScript implementation, Web Audio API synthesizer, dual Groq/Gemini routing, and Superphase sandbox—after learning the hard way not to put raw URLs in chat blocks or pretend non-existent download cards worked.
