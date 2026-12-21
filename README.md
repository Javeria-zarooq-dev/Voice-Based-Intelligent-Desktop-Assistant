# Voice-Based Intelligent Desktop Assistant (VBIDA)

A hands-free, voice-controlled productivity system for desktop environments — a Final Year Project (BS Information Technology, The Islamia University of Bahawalpur).

VBIDA lets a user control a desktop computer through natural-language voice commands instead of a keyboard and mouse: open and close applications, manage files and folders, search the web, and automate routine tasks simply by speaking. It is designed especially to improve accessibility for users with physical disabilities and to reduce repetitive manual effort for everyone.

## Objectives

1. Real-time voice recognition with under 1 second latency
2. NLP-based intent classification of natural-language commands
3. Application launch and file management by voice
4. Interactive Tkinter/PyQt GUI dashboard with live feedback
5. SQLite command logging and history
6. Accessible, inclusive design for differently-abled users

## Scope

**In scope:** voice command recognition, NLP intent detection and entity extraction, application launching/switching/closing, file and folder operations (create, open, rename, delete), web search commands, GUI dashboard with command history, local SQLite storage, wake-word detection.

**Out of scope:** cloud AI/ML model training, mobile/tablet support, multi-language support (English only in the first release), IoT/smart-home integration.

## Technology Stack

| Component | Technology |
|---|---|
| Core language | Python 3.x |
| NLP engine | NLTK |
| Speech recognition | SpeechRecognition library |
| Text-to-speech | pyttsx3 (SAPI5) |
| GUI | Tkinter / PyQt5 |
| Database | SQLite |
| OS integration | `os`, `subprocess`, `shutil` |
| Hardware | Microphone (built-in or USB) |

## Architecture

Five modular layers: Audio Capture (input) → Speech Recognition (processing) → NLP Intent Engine with NLTK (intelligence) → Command Executor (action) → Tkinter/PyQt GUI (presentation), with SQLite logging every command event and pyttsx3 giving spoken feedback.

## Documentation

- [Project Proposal](VBIDA_Proposal.pdf)
- [Software Requirements Specification (SRS)](<VBIDA_SRS (2) (1).pdf>)
- [Software Design Document (SDD)](VBIDA_SDD.docx)
- [Roadmap](docs/ROADMAP.md)

## Project Status

Documentation phase complete (Proposal, SRS, SDD). Implementation follows the roadmap in [docs/ROADMAP.md](docs/ROADMAP.md).

## Author

**Javeria Zrooq** — BS Information Technology, The Islamia University of Bahawalpur
