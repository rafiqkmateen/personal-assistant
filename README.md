# Personal Assistant

A voice assistant for a Windows laptop that you set up by clicking, not typing commands. You talk to it, it talks back, and its server runs on your own computer with your own keys.

Designed and directed by Rafiq, built with Claude.

![The assistant's home screen after answering a status question](images/assistant-home.png)

*The pictures on this page are examples.*

## What it does

- Answers by voice or text, using Claude, Gemini, ChatGPT, Grok, DeepSeek or Muse, one or several. You choose which answers first.
- Speaks in your own voice, made on the laptop from a short recording, or with an ElevenLabs voice. Voice is off until you tick it; without it, answers are written.
- Gives you sections you tick during setup: money, research, system tools, sports, AI usage, news, local films, drone and video editing, calendar, tasks, WhatsApp and voice.
- **WhatsApp:** shows incoming messages, translates them to English and sends your reply in the contact's language. It never sends a contact a message by itself; the only messages it sends on its own are the morning brief and update notices, to the number you choose.
- **Reverse Engineer:** reads a website, a program or an app and reports how it is built. It never runs the program.
- **Network Doctor:** a card for a separate program that checks your wired or Wi-Fi connection and says in plain words what is wrong. The program does not come with this setup. Without it, the card says it is not on this computer and links to its [public page](https://github.com/rafiqkmateen/network-doctor).
- Starts plain. It ships with nobody's accounts, keys, contacts, saved data or background pictures.

![A section of cards for this computer](images/assistant-system.png)

![A local news card for the city picked at setup](images/assistant-local-news.png)

## Setting it up

The setup window asks what to call your assistant. An eight-step page then shows that name and asks for an icon (a head or a robot), your city, which AIs to use, what it should do, what to have ready, your keys, backdrops and a final check. The first five steps come before the assistant is installed; the last three come after.

![The setup page: choosing what the assistant does](images/step3-what-it-does.png)

The full walkthrough is in the [installation guide](GUIDE-install.md).

## Architecture

| Part | What it is |
|---|---|
| Server | Python, FastAPI and Uvicorn, listening on `127.0.0.1` only, so other devices on your network cannot reach it |
| Interface | A page opened in the web browser you pick at setup (Google Chrome is recommended), connected over a local WebSocket |
| Speech to text | faster-whisper, running on the laptop |
| Own voice | OmniVoice, running on the laptop |
| AI | Claude, Gemini, ChatGPT, Grok, DeepSeek and Muse, called with your own keys |
| WhatsApp bridge | A small Node.js program using the Baileys library, listening on `127.0.0.1` only |
| Keys | Saved in Windows Credential Manager |

Safety by design: an AI reply can only trigger actions on a fixed list (search, open an approved shortcut, look at the screen, check for patches, read the calendar). Anything else it asks for is dropped.

## How it is tested

The setup's code lives in a private repository with an automated test suite of more than 180 test files. The tests are not part of this download.

Setup 1.7.1 holds the same program files as 1.7.0; only its built-in guide and troubleshooting pages changed. That was checked by comparing the two files. 1.7.1 itself was not installed or run.

On January 1, 2027, a script installed Setup 1.7.0 on one Windows laptop, as a second copy beside an existing one and with no AI key. It installed, started as far as its "No AI key yet" message, and uninstalled; its folder was gone afterwards and the other copy was unchanged. Not tested on 1.7.0: updating an older copy, Setup's folder page, the Backdrops, Finish and Done steps of the setup page, the assistant's home page, and a live AI answer.

## How to run it

You need a Windows 10 or Windows 11 laptop, an internet connection, a microphone and speakers, and a key for at least one AI.

1. Download the setup file, `Personal-Assistant-Setup-1.7.1.exe`, from this repository's Releases page.
2. Double-click it. Windows may say "Windows protected your PC", because the setup is not signed: choose **More info**, then **Run anyway**.
3. Follow the setup window and the setup page. It installs for your own Windows account, and Setup itself does not ask for administrator rights. If Python 3.14, Node.js or Google Chrome is missing, it asks before installing them, and their installers may ask you to allow that.

## Honest limits

- Windows only.
- The setup is not code-signed, so Windows may warn about it.
- It installs newer versions of Node.js, and security fixes for its Python parts, **without asking first**. A newer Node.js also affects other programs on your laptop that use it.
- The money cards that show figures work with Webull only.
- The sound from your microphone stays on the laptop. The words it hears go to the AI you chose, and to a web search service when it looks something up.
- WhatsApp is linked through Baileys, an unofficial library that WhatsApp does not endorse.
- Online services (the AI makers and the optional ones) need your own accounts and may cost money.
- The web search's spare browser is a large download that can fail on a network whose IPv6 does not work, whatever the internet connection (the download tool tries IPv6 first and gives up after 5 seconds). Setup retries with IPv4 only; web search still works with a Tavily key either way.
- Your own voice is a large download: the voice program, then a voice model of about 3.3 GB on the first start. The voice model is for non-commercial use only.
- Your own voice works best with an NVIDIA graphics card. Without one it is slower, and a part of an answer that takes longer than 30 seconds to make is shown but not spoken in that voice.
- The first start also downloads nearly 500 MB for speech recognition.
- Ticking Reverse Engineer downloads two free programs, Ghidra and Java, about 775 MB in all.

## License

The program is free to use, but not to copy or sell. This page and the guide are free to reuse (MIT, see [LICENSE](LICENSE)). Third-party parts keep their own licences; the credits page that ships inside the installed program names the ones carried inside it and the ones Setup or the app downloads.
