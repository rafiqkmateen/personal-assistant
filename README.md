# Personal Assistant

A voice assistant for a Windows laptop that you set up by clicking, not typing commands. You talk to it, it talks back, and its server runs on your own computer with your own keys.

Designed and directed by Rafiq, built with Claude.

![The assistant's home screen after answering a status question](images/assistant-home.png)

*All pictures on this page use a made-up assistant name, person, city and readings.*

## What it does

- Answers by voice or text, using Claude, Gemini, ChatGPT, Grok, DeepSeek or Muse, one or several. You choose which answers first.
- Speaks in your own voice, made on the laptop from a short recording, or with an ElevenLabs voice.
- Gives you sections you tick during setup: money, research, system tools, sports, news, local films, drone and video editing, calendar, tasks and WhatsApp.
- **WhatsApp:** shows incoming messages, translates them to English and sends your reply in the contact's language. It never sends a contact a message by itself; the only messages it sends on its own are the morning brief and update notices, to the number you choose.
- **Network Doctor:** checks your wired or Wi-Fi connection and says in plain words what is wrong and what to check first.
- **Reverse Engineer:** reads a website, a program or an app and reports how it is built. It never runs the program.
- Starts plain. It ships with nobody's accounts, keys, contacts, saved data or background pictures.

![A section of cards for this computer](images/assistant-system.png)

![A local news card for the city picked at setup](images/assistant-local-news.png)

## Setting it up

An eight-step page asks for a name and an icon (a head or a robot), your city, which AIs to use, what it should do, what to have ready, your keys, backdrops and a final check.

![The setup page: choosing what the assistant does](images/step3-what-it-does.png)

The full walkthrough is in the [installation guide](GUIDE-install.md).

## Architecture

| Part | What it is |
|---|---|
| Server | Python, FastAPI and Uvicorn, listening on `127.0.0.1` only, so other devices on your network cannot reach it |
| Interface | A page opened in Google Chrome, connected over a local WebSocket |
| Speech to text | faster-whisper, running on the laptop, with Chrome's speech recognition as a fallback |
| Own voice | OmniVoice, running on the laptop |
| AI | Claude, Gemini, ChatGPT, Grok, DeepSeek and Muse, called with your own keys |
| WhatsApp bridge | A small Node.js program using the Baileys library, listening on `127.0.0.1` only |
| Network Doctor | A separate program written in Go |
| Keys | Saved in Windows Credential Manager |

Safety by design: an AI reply can only trigger actions on a fixed list (search, open an approved shortcut, look at the screen, check for patches, read the calendar). Anything else it asks for is dropped.

## How it is tested

The code lives in a private repository with an automated test suite of more than 300 test files, more than 100 of them for the installer. The tests are not part of this download.

## How to run it

You need a Windows 10 or Windows 11 laptop, an internet connection, a microphone and speakers, and a key for at least one AI.

1. Download the setup file from this repository's Releases page.
2. Double-click it. Windows may say "Windows protected your PC", because the setup is not signed: choose **More info**, then **Run anyway**.
3. Follow the setup window and the setup page. It installs for your own Windows account, and Setup itself does not ask for administrator rights. If Node.js or Google Chrome is missing, it asks before installing them, and their installers may ask you to allow that.

## Honest limits

- Windows only.
- The setup and Network Doctor are not code-signed, so Windows may warn about them.
- It keeps Node.js and its Python parts up to date **without asking first**. A newer Node.js also affects other programs on your laptop that use it.
- The money cards that show figures work with Webull only.
- While the microphone is on, Chrome's own speech recognition also listens as a fallback, and Chrome sends that audio to Google.
- WhatsApp is linked through Baileys, an unofficial library that WhatsApp does not endorse.
- Online services (the AI makers and the optional ones) need your own accounts and may cost money.
- The web search's spare browser is a large download that can fail on a network whose IPv6 does not work, whatever the internet connection (the download tool tries IPv6 first and gives up after 5 seconds). Setup retries with IPv4 only; web search still works with a Tavily key either way.
- Your own voice is a large download: the voice program, then a voice model of about 6 GB on the first start.
- The first start also downloads about 460 MB for speech recognition.

## License

MIT: see [LICENSE](LICENSE). Bundled third-party code keeps its own licenses, which ship inside the installed program.
