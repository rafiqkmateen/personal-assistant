# How to install the personal assistant app

The personal assistant app is a voice helper for your Windows laptop. You talk to it, and it talks back. This guide shows you how to put it on your laptop, how to start it, and how to take it off again.

You do not need to type any commands. You only click buttons and answer questions.

## What you need before you start

- A Windows 10 or Windows 11 laptop.
- For your own voice, an NVIDIA graphics card is best. Without one, the laptop's processor makes the voice. It is slower, and how much slower was not tried. A part of an answer that takes longer than 30 seconds to make is not spoken in your own voice; the words still show on screen.
- Free space on the laptop for the app and the free programs it needs. Your own voice needs the voice program, which is a large download that Setup installs by itself when you tick Voice and keep your own voice: on a test laptop that already had the free programs, the app with the voice program took about 9 GB.
- An internet connection. The setup downloads some free programs.
- A microphone and speakers, or a headset.
- The sound from your microphone stays on your laptop. The app turns it into words there and does not keep the sound. The words can then go to the AI you picked, so that it can answer, and to a web search service when it looks something up.
- Some time. On that test laptop it took about half an hour, most of it answering the questions.
- Any keys or accounts you want to use (see "Keys and accounts" below). You can skip all of them and add them later.

### Have these ready

The setup page shows this same list on its step 5, made from what you tick. Only your AI key is needed to start; the rest can be skipped. You do not type any of them in on this step: you press **Install**, and the page opens again at **Connect**, with the boxes for them.

- A key for each AI you use: Claude from console.anthropic.com, Gemini from aistudio.google.com, ChatGPT from platform.openai.com, Grok from console.x.ai, DeepSeek from platform.deepseek.com, Muse from dev.meta.ai.
- Optional: a web search key (Tavily, from tavily.com), so searches run quietly; without it each search opens DuckDuckGo in a browser window.
- If you use Webull: your Webull app key and app secret.
- If you use GitHub: your GitHub address.
- For the sports card: your teams, one in each league, up to six leagues.
- Optional, for the sports card: your own free sports key from Highlightly (highlightly.net); the free plan allows 100 requests a day. Without it the card says the key is not added, and the WNBA and soccer teams cannot be listed.
- For In Theaters or Coming Soon: the cinema you go to, and Google Chrome on this computer; for Coming Soon also your cinema's Coming Soon page's web address.
- For Reverse Engineer: Google Chrome on this computer. Nothing to get for taking a program apart: Setup downloads Ghidra and Java, both free, from their makers after the install (about 775 MB). Reading a program needs the internet once.
- For Mission Planner: a DJI drone (the flight file is made for DJI).
- For DRS Companion: DaVinci Resolve Studio 21.2 or newer (paid). Setup downloads the latest Companion from its GitHub page (about 3 MB) and Companion fetches ffmpeg (about 169 MB) after this page. The page shows Companion's notice (see "Sections that can be added") at the top of this list.
- For Adobe Premiere Pro: Adobe Premiere Pro on this computer.
- For the calendar: your calendar's secret address (from Google Calendar's settings), or, to add events, Google's key file (a service account's .json file).
- For WhatsApp: your phone, to link WhatsApp when the assistant first starts.
- For your own voice: a .wav recording of 10 to 30 seconds of someone speaking clearly, and its exact words. Setup then installs the voice program (a large download; it is not a second voice) by itself, with no question. For the online voice: an ElevenLabs key and, if you want a certain voice, its voice id.
- Optional, for your own voice: an ElevenLabs key as a backup that speaks only if your own voice can't.
- Optional, for the backdrops behind Home, each section you tick, and Calendar, Tasks and WhatsApp if ticked: a photo (.jpg, .jpeg, .png or .webp) or a video (.mp4, .mov, .mkv, .webm, .avi or .m4v) for each, 4 GB at most. A video is cut to its first 30 seconds and plays without sound; a photo becomes a still. Each keeps its own shape: Setup never cuts or enlarges it, and only makes a very large one smaller (to fit 3840 by 2160 behind Home and the sections, 1920 by 1920 behind Calendar, Tasks and WhatsApp). On the screen it fills the screen, and only what does not fit is trimmed, evenly from both sides (one centred cut).

## What is not included

This copy of the app is plain. It does not come with anyone's own things:

- No face video. The circle beside your assistant's name shows a small turning globe in a circle, or a photo you add on the setup page's **Backdrops** step.
- No background pictures or Home video. You get a plain dark background until you add your own (see "Step 5: Connect and finish").
- No special voice. You choose between a voice made on your own laptop from a recording you provide, and the online ElevenLabs voice.
- No accounts, keys, contacts, or saved data. You bring your own.

## Step 1: Start the setup

1. Find the setup file in your Downloads folder. Its name starts with `Personal-Assistant-Setup-`, then comes its version number.
2. Double-click it.
3. Windows may show a blue box that says "Windows protected your PC". Click **More info**, then **Run anyway**. This happens because the setup is not sold in a store.

The setup does not ask for administrator rights. It installs for your own Windows account only. If Node.js or Google Chrome is missing and you let the setup install it, that program's own installer may ask you to allow it.

## Step 2: Click through the setup window

A normal setup window opens. Its first page, headed **"Updates happen by themselves"**, tells you the assistant updates its helper programs without asking first (see "Updates" below). Read it and click **Next**, or click **Cancel** to stop before anything is installed. The following page asks **"What do you want to call your assistant?"** Type the name you want, or leave the suggestion. That name is the name of your assistant's folder, of its icons on the desktop and in the Start menu, and of how it introduces itself. If your assistant is already installed, the page suggests its name (or, if its setup never finished, its folder's name) and says where it is: keep that name to update it, with your settings and data kept. If you removed it before and kept your own things, the page offers that name again and says where they are: keep it to get them back. A different name installs a separate, second copy in a new folder in your app data folder (AppData\Local), not next to this one. Windows then lists only the copy you installed last (see "How to remove it"). If your laptop has more than one web browser, the next page, **Choose a web browser**, lists the installed browsers and one must be picked (Chrome is picked to start when you have it, else Windows' own default; over an earlier copy, the one you picked there): your assistant, Setup's page and **Settings** open in it. Click **Next** again until the button says **Install**, and click it. The folder it suggests already uses your name; keep it.

The folder page shows only when Setup finds no installed copy of the assistant. When it finds one, the name you type decides the folder. If you choose another folder on the folder page, with **Browse** or by pasting it, the setup keeps it, also when you go back to the name page. To install over a folder that already holds a copy of the assistant, choose that folder itself. If Setup says the folder already exists, click **Yes**.

![The name page: What do you want to call your assistant?](images/02-name-page.png)

Nothing is copied or downloaded yet. First a small window opens and the setup page opens in the web browser you picked (Step 3). The one thing that can come before it is Python 3.14: if your laptop does not have it, a box asks whether to install it first, because the setup page runs on it. **Yes** opens a second window that installs it (a few minutes), and then the page opens. **No** installs nothing and leaves you at the **Install** button.

## Step 3: Choose what you want, and read what to have ready

**The setup page opens in your web browser.** It runs on your own laptop only. Its first five steps come before anything is installed (they are described under "The setup page's steps" below): **Name**, **Your city**, **Your AIs**, **What it does** and **Have these ready** (called **Get ready** in the list on the left). On **Have these ready**, tick **I have read this list**, then press **Install**. Your choices are kept and the setup window starts copying files.

If you close the page or its small window before pressing **Install**, or leave the page alone for 30 minutes (it then closes by itself), nothing is installed and nothing on your laptop is changed, also when an earlier copy is installed: the setup window says which it was, and **Install** opens the page again with the choices you made. If you are installing over an earlier copy, the page starts with your earlier choices. Choices you made in a setup you left unfinished come back the next time, unless you have since pressed **Finish** or saved in **Settings**: then the page starts from what you saved.

![The setup window while it copies files](images/03-copying-files.png)

## Step 4: Let it download what it needs

A second window opens and shows a list of steps. It checks your laptop for the free programs: Python 3.14 (found already), Node.js, and Google Chrome. If one is missing, the setup asks before it installs it, using Microsoft's own app store tool. The assistant needs Node.js, so the setup stops if that cannot be installed; if Chrome or FFmpeg cannot be, it says so and goes on. FFmpeg is optional (voice notes and your own pictures and videos need it): when it is missing, the **What it does** step of the setup page has a tick for it, and this window installs it only if you ticked it, with no question. After the Python parts it also downloads the browser that web search uses when there is no Tavily key (a large download). It tries up to three times. If it still fails, Setup says so and goes on; everything else is set up. This browser is only the spare: web search uses it only when there is no Tavily key, the hourly or monthly limit is reached or Tavily fails, so with a Tavily key saved you can leave it. On some laptops this download fails whatever the internet connection: the download tool tries the IPv6 address first, and where the network's IPv6 does not work it gives up after 5 seconds, while the same file downloads normally in Windows. So after a failed first try Setup tries again with the IPv4 address only, which gets past it. If that also fails, running Setup again will not fix it, but it tries the download each time it runs. That browser is kept in a folder other programs may share, so removing the app asks about it (see "How to remove it").

- This can take a while, mostly because of the downloads.
- You may see a few small windows open and close. That is normal.
- Do not close the setup window while it works.
- If you see a line saying npm blocked 2 install scripts, ignore it. They are harmless and WhatsApp works without them.

If you already have these programs, this step is quick.

## Step 5: Connect and finish

**The setup page opens again in your web browser**, at its **Connect** step, with the choices you made before the install. **Have these ready** is not shown again, and **Get ready** is gone from the list on the left. Work through **Connect** and **Backdrops** and press **Finish** on the last step. You can still go back to the first four steps from the list on the left.

### The setup page's steps

It has eight steps. Steps 1 to 5 come before the install (Step 3 above); steps 6 to 8 come after it.

1. **Name.** The name you already gave, shown as it is. If you are installing over an earlier copy, this step also tells you about keys you need to type again. Under the name, pick the **Icon**: **Head** (the usual one) or **Robot**. It changes your Desktop, Start menu and Settings icons and the icon on the app's own tab and window, and you can change it later in **Settings**.
2. **Your city.** Start typing and pick your city from the list. The page shows what it found, including your screens, and your first name, units, clock and languages as Windows has them; check each one. You can correct them, and each screen's name and size. Under **Found from your city** there is one optional box, **Water, power and gas alerts**: type the web address of the page where your water, power or gas company lists its cuts, and the news card shows what it finds there. Empty the box to stop.
3. **Your AIs.** Tick every AI you use: Claude, Gemini, ChatGPT, Grok, DeepSeek or Muse (Meta's AI), one or more. **Next** works only once at least one is ticked. You type their keys later, on **Connect**, after the install. If you tick two or more, the page asks **Which one answers first?** To use another one for a while, say or type "switch to" and its name: "switch to Gemini", "switch to ChatGPT", "switch to Grok", "switch to DeepSeek", "switch to Muse", "switch to Claude" (Haiku), "switch to Sonnet" or "switch to Opus"; after 5 minutes with no message, the one that answers first is back. If you do not tick Claude, the page says that looking at your screen needs a Claude key. ChatGPT, Grok, DeepSeek and Muse are paid by use: each needs credit or a card on its maker's website before its key works.
4. **What it does.** Tick the sections and the single items you want. You can add your own web pages as buttons, and sections of your own. Under **AI**, **Claude Usage** is offered only when Claude is ticked on **Your AIs**, and **Gemini Usage** only when Gemini is ticked; ChatGPT, Grok, DeepSeek and Muse need no tick: each one's usage card appears in the **AI** section by itself once its key is saved. With neither Claude nor Gemini ticked, the **AI** section has nothing to tick. Unticking Claude or Gemini later takes its usage card off; the card of one of the other four follows its saved key. A section holds up to six items; there is no limit on sections, and when they are more than your screen holds, the app's menu scrolls. **Take everything as it is** ticks every section. **Stock Portfolio Status** needs both Webull accounts ticked. **IBKR Tracker** opens your Interactive Brokers page and shows no figures. Under **Everyday tools**, tick Calendar, Tasks, WhatsApp or Voice if you want them; all four start unticked. Setup asks what each ticked one needs. With Voice ticked and your own voice picked, Setup installs the voice program by itself near the end of the install, with no question (see "Which voice" below). An unticked tool is turned off in the app: Calendar, Tasks and WhatsApp are not in its menu, and with Voice unticked the answers are written, not spoken, and the voice program is not started. Unticking one later in **Settings** keeps what you saved for it (the folder, calendar name, number or voice), so ticking it again brings it back as it was.
5. **Have these ready** (**Get ready** in the list on the left). A list of what to have at hand for what you ticked, such as a key for each AI you ticked on **Your AIs**. Get those things now, so you are not stopped halfway. Only your AI key is needed to start; the rest can be skipped. Tick **I have read this list**: **Install** works only once it is ticked. This is the only place the list is shown. If you go back and change your ticks, the list changes and you tick it again. **Download this list** (the blue button under "Click here to keep a copy of this list.") saves it as a text file with your downloads (it does not print it) and keeps your ticks, so you can stop, gather the things and run Setup again later. Once you press it, a new line under it says whether your ticks were saved; Setup cannot tell whether the file was kept, so if no file came, press the button again. The file holds no keys.
6. **Connect.** Each AI you ticked on **Your AIs** gets its own key box; **Where to get it** shows how to get that key. At least one ticked AI needs its key, typed here or saved before (on a rerun or in **Settings**); the others can wait. Until one has it, **Next** here (and **Finish**, or **Save** in Settings) goes no further and says: Type a key for at least one AI you ticked (with their names), or use one saved before. Without a key the assistant stops at start with "No AI key yet". To change which AIs you use, go back to **Your AIs**. The page then asks only what your ticks need. For the voice made on your laptop, pick your recording with the file button and type its words, or pick the text file (see "Which voice" below). For **Sports Teams** it first asks for your sports key (optional), then which leagues to follow (six at most) and one team in each: NFL, MLB, NBA and NHL teams are built in; the WNBA and soccer teams are listed from the league's table on Highlightly, with your key. If a list cannot be read, it says why and offers **Try again**. Teams picked at an earlier setup are found again by name and shown ticked; one that cannot be found is listed to pick again and stays saved until you do.
7. **Backdrops.** First an optional photo for your assistant, then a photo or a video behind each place, or plain; you can leave everything as it is (see "Backdrops" below).
8. **Finish.** Check your answers; each row you can change has a **Change** button (the name was given in the Setup window; your AIs' **Change** goes back to **Your AIs**, their keys' to **Connect**). Press **Finish**. As on **Connect**, it needs one ticked AI with a key typed or saved before. Your AI keys are checked then; if one is refused, nothing is saved and the page tells you which. This can take up to two minutes, because your city's local newspapers and a things-to-do page are looked up. It is not stuck.

The last screen says what was found and set up, and what is still to add. To add or change anything later, open **Settings** (see "How to change your answers or keys later").

The pictures below show the steps with made-up answers. Step 3, **Your AIs**, has no picture, and the one of step 6, **Connect**, is further down, under "Keys and accounts".

![Step 1, Name](images/step1-name.png)

![Step 2, Your city, with your name, units, clock and screens below it](images/step2-city.png)

![Step 4, What it does: sections and items to tick](images/step3-what-it-does.png)

![Step 5, Have these ready](images/step4-have-ready.png)

![Step 5, the Download this list button under the list](images/step4-download-button.png)

![Step 7, Backdrops: one choice for each place](images/step6-backdrops.png)

![Step 8, Finish: your answers, with a Change button on each row you can change](images/step7-finish.png)

### Backdrops

On the **Backdrops** step, Home, each section you ticked, and Calendar, Tasks and WhatsApp if you ticked them, each get three choices: **Leave it as it is**, **Plain**, or **A photo or video**. Each row says what it has now. For a photo or a video, pick the file with the file button; it is sent to Setup on your laptop (a large video can take a few minutes; keep the tab open until the row says **Ready**). After the page, the setup window makes each one into a silent loop behind that place (a video is cut to its first 30 seconds). This needs the free program FFmpeg: if it is missing, the setup installs it then, without asking again. If it cannot, your picks wait, and running Setup again makes them. Your own file is never changed. Each keeps its own shape (a video is kept in the shape it is shown in); the screen trims only what does not fit, evenly from both sides. A backdrop an earlier setup made (before setup 1.0.6) stays cut to its old shape until you pick its photo or video again. Each photo or video for Home and your sections also gets a name, shown over its place (over Home it replaces the city's name; with no name, Home shows only the small word Home). Under each name box a line says what shows there. Calendar, Tasks and WhatsApp show no name, so they have no name box. When you pick a file for a place with a name box, one small still picture of it is sent to your own AI (the one that answers first, or another you use with a key) to suggest the name; the step says which company gets it before anything is sent, and nothing else is sent. The AI suggests a place or subject only when it is sure, and never names a person from a face. You can change the name or empty it, and a name you typed is never replaced. With no AI key, or when the AI is not sure, the box stays empty for you to type. In **Settings** you can name or rename a backdrop you already have without picking its file again; if you pick a new file and then go back to **Leave it as it is**, its name stays as it was. Setting a place to **Plain** removes its name. Above the backdrops, at the top of the step, you can add one optional photo for your assistant (.jpg, .jpeg, .png or .webp, 15 MB at most): the installed page shows it in the small face circle beside the assistant's name, centred and filling the circle; without one, the circle shows a small turning globe in a circle. Pick **A photo** and choose the file, **No photo (the globe)** to take it away, or **Leave it as it is**. With a photo added, the circle by the message box shows your photo. Press G to swap between your photo and the turning globe. It remembers your last choice. With no photo, the circle shows the globe and G does nothing. G does nothing while you are typing. Setup keeps its own copy, so your file is never changed or deleted, and the photo stays on this computer: it is never sent to an AI. It is kept when you run Setup again. A place you leave as it is keeps what it has, also when you run Setup again or install over an earlier copy; a place with no backdrop of its own stays plain dark. (On a copy where an earlier setup made loops from your own pictures, those loops are kept and still take turns behind the places with no backdrop of their own.)

**The small word under each node.** Below the backdrops, on the same step, each node you ticked has one optional box for the small word shown under its name on the screen (30 letters at most). Type your own word, or leave the box empty to show the word the node came with. A word is kept when you run Setup again, and you can change it in **Settings**.

**The small line under each menu entry.** At the bottom of the **Backdrops** step, each section and tool in the side menu has one optional box for the small line shown under its name (30 letters at most). Type your own, or leave the box empty to show the line it came with. Home has no box here: its line is the name of its backdrop. A section you made yourself has no box either.

If you close the page before pressing Finish and it opens again, your answers come back; keys are typed again. When you run Setup again later, a key box you leave empty keeps the key already saved. If the page cannot open before the install, nothing is installed. If you close its tab after the install, or leave it for 30 minutes then, it opens once more by itself, with your choices and any photos or videos you sent (a reload of the page is fine). If it cannot open after the install, or you close it again, the setup asks typed questions instead, described below; their suggested answers, shown in square brackets, are the choices you made on the page, so pressing **Enter** keeps each one. What the typed questions do not ask is kept as you chose it on the page too: the single items and your own web pages and sections, every AI you ticked, the calendar choice, the backdrops (a photo or video you sent is still made into its loop) and their names, and the assistant's photo (or **No photo**). Keys are never kept by the page, so type them again. There are no "right" answers. The setup finds a few things by itself, such as your screens and where your city is; the rest you choose.

**What is already saved.** Almost every answer on the page carries one large mark, so you can see at a glance what your assistant has saved, at setup and in Settings. Inside each box, or right under it where there is little room (the assistant's name, your city and the country, time zone and position found from it, the local newspapers and things-to-do page Finish saved for it, each screen's name and size, your name, units, clock and languages, the **More about you** boxes in Settings, every key box, the Google key file, your own voice's recording and its words, the ElevenLabs voice id, and the other boxes the questions ask) it says **Saved** in green when the box holds what is saved, or **Not saved** when nothing is saved there or you have changed it and not saved it yet. A key, file or recording box says **Saved** while one is stored and the box is empty; as soon as you type or pick a new one it says **Not saved** until you press **Finish** or **Save**, and emptying it again shows **Saved** again. A box that keeps what is saved when you empty it (such as your name or the **More about you** boxes) still says **Saved** when empty. On a radio button or a tick, such as a section, a node, an everyday tool, an AI, the calendar choice or a backdrop, **Saved** sits on the choice itself that is saved; a question with nothing saved says **Not saved** by its title. On a first install nothing is saved yet, so every mark says **Not saved** until you press **Finish**. When the page first opens, the box with the assistant's name may have no mark yet; that is normal. A saved key box is also outlined in green with "Saved (leave empty to keep it)" written inside it. A saved box stays empty because the page never reads a key, a file or a recording back; leave it empty and what is saved is kept, or put in a new one to replace it. If only the recording or only its words are saved, the Voice card says which one is missing; pick the recording and type its words, as both are saved together. The list of what to have ready, the backdrop rows (a place showing your My Media pictures and videos says so), the cinema question and the Finish summary also say what is saved and kept, so you never need to enter it again.

The typed questions cover:

- **Everyday tools.** Whether to turn on Calendar, Tasks, WhatsApp and Voice. Each starts off on a first install (skipping it leaves it off); when you run Setup again, pressing Enter keeps what you had. What a tool needs is asked only after a yes.

- **Software and keys.** See "Keys and accounts" below. If you type a key for Gemini, ChatGPT, Grok, DeepSeek or Muse, it also asks which AI answers you.
- **Sections.** Yes or no for Financial Engines, Market Research, AI, each Drone Ops & Editing part (Mission Planner, DRS Companion, which shows Companion's notice first, and Adobe Premiere Pro) and System Applications (skipping System Applications keeps it on). Only after yes to Financial Engines, it asks for your Webull app key and secret.
- **Voice and listening.** If Voice is on: which voice to use and what that voice needs (see below), other names the assistant answers to, and other ways speech may spell its name.
- **You and your assistant.** Your name, how it should address you, the languages you speak, your units, your clock style (12-hour, 24-hour, or computer, which follows the clock setting in Windows; skip it for 24-hour) and a name for each of your screens. Two screens cannot have the same name. If Windows cannot tell a screen's size, the setup then asks its size in inches; you can skip that. When the assistant asks which screen it may look at, it calls each screen by the name you gave here, and understands that name in your answer (a name such as "Screen 1" by its number). Words such as laptop, big monitor or both keep working. Two screens of the same size cannot be told apart by their saved sizes, so those keep the names Windows gives them.
- **WhatsApp and the morning brief.** Whether to use WhatsApp. Only if you say yes, it then asks which number gets the morning brief and whether to turn WhatsApp voice notes into text.
- **Calendar and tasks.** Whether to show the Google section with Google News (this answer alone switches that section on), your Google key file, your Google calendar's name written like an email address (for your main calendar, your Gmail address), your calendar's secret address (see "Keys and accounts"), all only if Calendar is on, and, if Tasks is on, the folder for your to-do list. Your tasks are written in one file, `Tasks.md`, in that folder. Skip it to use the `user-tasks` folder inside the app's folder (see "Where the app's folder is").
- **Your GitHub page.** Optional. Paste the address of your own GitHub page, written like `https://github.com/yourname`, to get a GitHub button under System Applications.
- **Place and interests.** Your city (the setup looks it up and asks if it found the right one; pressing Enter there means yes. If it cannot find your city, or you say no three times, it asks where your city is instead: its latitude, longitude, time zone, country and the country's two-letter code), whether you want an exchange rate (and, if you do, the two currencies; its chart shows the past 14 days from the first start, when the free service for past rates answers), and whether you want the sports card and cinema showtimes. For the sports card it asks what to call it, whether you root for your own city's teams, your sports key (optional, see "Keys and accounts"), which leagues to follow (six at most) and one team in each. If more were saved before than that allows (more than six leagues, or two teams in one league), nothing is removed by itself: the page lists your saved teams and goes on once you untick down to the limits, and the typed questions ask again (**skip** keeps them all for now). Teams picked at an earlier setup are found again by name; one that cannot be found is listed by name and league to pick again, and stays saved until you do. For the cinema, the setup lists the cinemas near your city: pick one by its number, type **all** for every listed one that has a web address (five at most), or type **own** to give a name and web address yourself. If the cinema you pick shows no web address, the setup asks for the address of its showtimes page: search for the cinema's name in your web browser, open the page of its website that lists the showtimes, and copy the address from the address bar. It asks again until you paste one; type **skip** to leave the cinema out. With a cinema chosen, it also asks for the address of that cinema's Coming Soon page, which you can skip.

If you are not sure, type **skip**. When an answer is shown in square brackets, or the question says Enter keeps one already saved, pressing **Enter** keeps it. You can change any answer later.

### Which voice

You choose between two voices. The setup page calls them **My own voice** and **An online voice**. The typed questions ask for one word instead, **local** or **elevenlabs**:

- **My own voice** (typed: **local**) makes the voice on your own laptop from a sample recording you provide. It needs the voice program, a large download. The voice program is not a second voice: it is what makes your recording speak. When Voice is ticked and you picked your own voice, Setup installs the voice program by itself, with no question, near the end of the install. When the voice program is already on this computer, Setup keeps it as it is. With the online voice, or with Voice unticked, it is not installed. Ticking Voice later in **Settings** does not install it (Settings asks nothing about it): run Setup again, with Voice ticked and your own voice picked, to install it. The first time the assistant starts after that, the voice program also downloads its voice model from the internet (about 3.3 GB), and replies are not spoken until it is done and loaded. The words still show on screen. The voice model is for non-commercial use only. Use your own voice, or a voice you have permission to copy.
- **An online voice** (typed: **elevenlabs**) uses the online ElevenLabs service. It needs an ElevenLabs key. You can also give an ElevenLabs voice id, which picks the voice; skip it for a standard voice.

For **My own voice**, which is also what you get if you skip the typed question, have two files ready:

1. **A recording** of someone speaking clearly, 10 to 30 seconds long, saved as a `.wav` file of 15 MB or less.
2. **The words in that recording**, typed exactly as spoken, in a plain text file (`.txt`). Notepad makes one.

The setup page has a button to pick each file. The typed questions ask for each file's full path. To get it, find the file in File Explorer, right-click it, choose **Copy as path**, and paste it into the setup. The setup copies both files into the app's folder and leaves yours where they are.

If you skip them, your own voice is silent. Later, either run the setup again, or put the recording in the app's folder (see "Where the app's folder is"), under `voice\personal-voice`, as `sample.wav`, with the words in `sample.txt` beside it.

**A backup voice (optional).** With your own voice, you can also give an ElevenLabs key (and, if you like, a voice id) as a backup: on the setup page under **My own voice**, or in the typed questions right after the Voice question. The backup speaks only when your own voice can't, for example when the voice program is not installed or fails. While your own voice is still loading after a start, the backup stays quiet: the words show at once and are spoken in your own voice when it is ready (a line that has waited two minutes stays unspoken, and the lines after it are not held). If your voice has still not loaded half an hour after the start, the backup speaks. The words it speaks are then sent to ElevenLabs. Without a backup key, nothing is sent and the assistant is silent at those moments. Skipping the backup is fine: Setup does not list it as missing.

## Keys and accounts

Some parts of the app use online services. Each service gives you a "key". A key is like a long password that lets the app use the service for you.

The setup page asks only for the keys your ticks need, on its **Connect** step. The typed questions ask for each key by name, one at a time.

- **Anthropic key** (for Claude) **or another AI's key.** One AI key lets the assistant understand you and answer; you can give more than one. Without any AI key, it can listen but cannot answer questions. Looking at your screen ("look at my screen") needs the Anthropic key: only Claude reads pictures. City News puts its headlines into English and sums up the day only with an Anthropic key, and a cinema page with no film list built in needs one to be read. The page asks for the key of each AI you tick on **Your AIs**, and goes past **Connect** only once at least one of them has its key, typed or saved before.
- **Gemini, OpenAI (ChatGPT), xAI (Grok), DeepSeek and Meta (Muse) keys.** Optional; each lets that AI answer you. Get them at aistudio.google.com, platform.openai.com, console.x.ai, platform.deepseek.com and dev.meta.ai. ChatGPT, Grok, DeepSeek and Muse are paid by use: add credit or a card on that website first, or the key is refused. If a Grok key is refused, check the key's permissions in the xAI console.
- **ElevenLabs key and voice id.** The key is needed if the online ElevenLabs voice is the one you use: on the page when you pick **An online voice** under Voice. The voice id can be skipped; you then get a standard voice. With your own voice, they are an optional backup (see "Which voice" above).
- **Google Calendar secret address.** Optional. Lets the assistant read your calendar. In Google Calendar: **Settings**, click your calendar, **Integrate calendar**, copy **Secret address in iCal format**. For more than one calendar, put commas between the addresses. The page asks for it when you tick Calendar and choose to read it, or to read it and add events, in a box titled "Secret addresses of calendars to show (yours can go here too)"; under the box it says how many addresses are saved, for example "2 addresses saved" (never the addresses themselves).
- **A Google key file** (Google calls it a service-account key). Optional. It lets the assistant add, change and delete events. The page asks for it when you choose **Read it and add events**; the typed questions ask where the file is on your laptop. The file stays where it is. Setup then shows an email address from that file: in Google Calendar, share your calendar with that address and choose "Make changes to events". Without this step the assistant cannot add events.
- **Webull app key and app secret.** Asked only if you use Webull: on the page when you tick a Webull node, and in the typed questions after a yes to Financial Engines.
- **Sports key (Highlightly).** Optional, and asked only when you tick Sports Teams: on the page on the **Connect** step, before the team lists, and in the typed questions before the teams. Get it free at highlightly.net: sign up, then copy your API key. The free plan allows 100 requests a day; the card counts its requests, and Setup's team lists, and stops at 90. The key goes only to Highlightly. NFL, MLB, NBA and NHL teams are listed without it; the WNBA and soccer teams need it. Without it the card says the sports key is not added, and the last screen lists it as still to add; **Settings** adds it later. Setup sends no request only to check it.
- **Web search key (Tavily).** Optional. Tavily is the first search service the assistant uses: it searches quietly, with no window. The setup page asks for it on its **Connect** step, under **Web search** (**Where to get it** shows how), and the typed questions ask too. Without it, each search opens a browser window on DuckDuckGo. Skipping it is fine: Setup does not list it as missing.

### How to make the Google key file

You do this once. Google may word its screens a little differently.

1. Go to `console.cloud.google.com` and sign in with your Google account. Accept Google's terms if it asks.
2. At the top, click the project list, choose **New project**, give it any name and click **Create**. Make sure that project is the one selected.
3. In the search box at the top, type **Google Calendar API**, open it and click **Enable**.
4. In the search box, type **Service accounts** and open that page. Click **Create service account**, give it any name, click **Create and continue**, then **Done**. You do not need to give it any role.
5. Click the new service account, open the **Keys** tab, click **Add key**, then **Create new key**, choose **JSON** and click **Create**. The file downloads to your laptop.
6. Keep the file somewhere safe and show it to nobody. On the setup page, under Calendar, pick **Read it and add events**, click **Choose File** beside "Google key file (a service account's .json file)" and choose the file. Only the typed questions ask for its full path instead (right-click the file, **Copy as path**).

If you already have a service account in Google Cloud, you need only steps 5 and 6: download a new JSON key for it and give that file to the setup.

Good to know:

- **Every key can be skipped.** Press **Enter** to skip one. If a key is already saved, Enter keeps it.
- When you type a key, it does not show on the screen. That is on purpose.
- Your keys are locked in Windows' own safe place for passwords. They are never saved in a plain file.
- The setup never asks for your passwords. If a site needs you to sign in, you sign in yourself in Chrome.

![The Connect step: type the key of an AI you ticked; the key stays hidden](images/step5-connect.png)

WhatsApp is optional. If you want it, you link your phone the same way you link WhatsApp on a computer. WhatsApp does not endorse the add-on used here and could limit your account for using it.

**Keys belong to one copy of the app.** Each copy saves its keys under its own name, made from its folder, so it never touches the keys of another assistant on the laptop. If you install into a new folder or under a new name, type your keys again.

If you are installing over a copy made by a much older setup file, which kept keys under another name, the **Name** step says so: type your keys again once. Any other earlier copy keeps its keys. The old entries stay in Windows **Credential Manager** until you remove them yourself; Setup tells you what they are called, and leaving them does no harm. Run the new setup over the earlier copy; do **not** first remove the earlier copy and choose to delete its data, because its old remover also deletes every entry with that name, including another assistant's.

## Step 6: Finish

After you press **Finish** on the setup page, the setup's text window goes on with what is left. If you ticked DRS Companion, it now downloads the latest Companion (about 3 MB) from its GitHub page, checks it against the size and fingerprint GitHub publishes for it and runs its setup without questions. Companion's setup also fetches ffmpeg (about 169 MB) if it is not there, and Python (about 33 MB) if none is found, so this can take several minutes with nothing moving on screen. The window says how it went, and says it again at the end.

The setup's text window closes by itself a few seconds after the last step. Only when a step stopped does it wait and say **"Press Enter to close this window"**: read what it says, then press **Enter**. If you close the window yourself before it is done, the setup says so and is not finished: run it again.

When the setup is done, it says **"The personal assistant is installed."** It also puts an icon with your assistant's name on your desktop and in the Start menu, showing the assistant's own picture (the head, or the robot if you picked it). If you install over an earlier copy, the existing icon gets the new picture (Windows may take a moment to show it). If the assistant was running when you installed over it, Setup starts it again and says so, or says that it could not. Click **Finish**.

![The last page, with your assistant saying hello once your choices are saved](images/step8-done.png)

## How to start it

1. Double-click your assistant's icon on your desktop (it has the name you chose).
2. Wait about 30 seconds. The assistant's page opens in the web browser you picked in Setup.
3. You see a small turning globe in a circle beside your assistant's name, or your photo if you added one. That is your assistant.
4. Say something, or type in the box at the bottom.

Ask "what time is it" and it answers from your computer's own clock, on the clock you chose at setup.

The first start can take a few minutes longer while it gets ready: on the first start it downloads its hearing (the speech-to-text model that turns what you say into words, about 460 MB) from the internet. This happens once.

## Where the app's folder is

The app is installed in the `AppData\Local` folder of your own Windows account, in a folder named after your assistant. For an assistant called Nova it is `C:\Users\<your Windows user name>\AppData\Local\Nova`. Setup keeps only the letters, digits, spaces, dots, dashes and underscores of the name; if none are left, or the name is one Windows keeps for itself (such as CON), the folder is called `Assistant`. A name longer than 40 characters is cut to 40 for the folder.

Windows hides the AppData folder, so open the app's folder this way. You do not need to show hidden files:

1. Press the **Windows key** and **R** together. A small **Run** box opens.
2. Type `%LOCALAPPDATA%\` followed by your assistant's folder name, for example `%LOCALAPPDATA%\Nova`.
3. Press **Enter**. File Explorer opens the app's folder.

Inside it are `voice\personal-voice` (your own voice's recording and its words) and `logs` (the install log).

## How to change your answers or keys later

Open **Settings**: in the Start menu, click your assistant's name followed by **Settings** (for example **Nova Settings**), or click **SETTINGS** next to the stop button on the assistant's own page. A small window opens, and the setup page opens in your browser, filled with what you saved. It has the same steps as at setup, except **Have these ready**, which is shown only once, at the start of setup.

- **Add or remove** sections and single items, your own included, and change your own web pages and sections.
- **Change your answers**: your city, your screens, your AIs, the questions on **Connect**, and the backdrops. As at setup, **Save** needs at least one ticked AI with its key, typed or saved before.
- **Voice**: ticking Voice here turns it on in the app, but Settings asks nothing and never installs the voice program. If your own voice needs it, run Setup again with Voice ticked (see "Which voice").
- **More about you, and your to-do folder** (on the **Your city** step): how it addresses you, other names it answers to, ways its name is misheard, and your to-do folder. Each one is optional. A box you empty keeps what was saved.
- **Keys.** A key already saved says **Saved** in its box; it is never shown. Leave the box empty to keep it, or type a new one to replace it.
- Anything you do not touch stays exactly as it was, backdrops too.

Press **Save** on the last step. The Settings window then makes any new backdrops and, if the assistant is running, restarts it so your changes show. If you close the page without saving, nothing changes.

Double-clicking the setup file again also works: it sees the app is already there, keeps your settings and saved data, and opens the same page.

## Sections that can be added

- **AI** shows usage cards: **Claude Usage** if Claude is one of your AIs, **Gemini Usage** if Gemini is, and one for each of ChatGPT, Grok, DeepSeek and Muse whose key is saved, with the use the assistant counted and the company's own limit or balance figure where it gives one. The Claude and Gemini cards show what the assistant itself used and what it cost, and how much of your plan is used, with a button that opens the maker's own page for your plan limits. To read the plan, the assistant opens the maker's usage page in its own hidden browser, which must be signed in to your account; for Gemini a window may open and ask you to sign in. The Claude Usage card also has a **Restart Claude** button when the Claude app is on your laptop.
- **Stock Portfolio Status** adds up your two Webull accounts only. Interactive Brokers is not included; **IBKR Tracker** is a button to your Interactive Brokers page. Money items are offered only where the app has a connection or a key (Webull); for any other broker, use its own website or app.
- **Network Doctor** does not come with this setup. It is a separate program with its own setup: install it on its own to use the card. Versions 1.1.3 and older brought it along: after an update from one of them the card says it is missing until you install it on its own, and you then trust your devices again. The setup does not set up its weekly speed check or its background alerts, so those parts of the card stay empty.
- **Reverse Engineer** reads websites straight away. To read a program it needs the internet once. To take a program apart it also needs two free programs, Ghidra 12.1.4 and a Java 21 JDK. When Reverse Engineer is ticked, the setup downloads both from their makers after the page (about 775 MB), checks each against the maker's published fingerprint, and puts them in the `tools` folder of your Windows user folder; one already there is left as it is. If a download fails, the setup says which one is missing and goes on; open **Settings** and press **Save** to try again. Ticking Reverse Engineer later in **Settings** downloads them too. The card tells you when they are missing.
- **Drone Ops & Editing** has three separate choices; tick only the ones you use. Each part shows in the menu and answers spoken commands only when it is ticked.
  - **Mission Planner** plans a drone flight on a map and saves it for the controller. The map starts on no real place. The flight file is made for DJI drones.
  - **DRS Companion** opens DRS Companion, its own app for editing drone footage in DaVinci Resolve Studio, by its Desktop icon (or its Start menu icon if the Desktop one is gone). The card shows the letters "DRS". Before you choose it, the setup page, **Settings** and the typed questions show this notice:

    **Read this before you choose DRS Companion**

    **You need DaVinci Resolve Studio 21.2 or newer, the paid version. With the free or an older version, Companion cannot be used.**

    - Windows 10 or 11, 64-bit (tried only on Windows 11), with Chrome or Edge.
    - An RTX 5070 or better graphics card is recommended, not required. On a card with 8 GB, Resolve can stop with its graphics error 702.
    - The setup file is not signed, so Windows may warn you.
    - Resolve has sometimes crashed while closing after being used with Companion.
    - If you use Companion to close Resolve and it is still open after 60 seconds, it is forced closed. Your project is saved first.
    - Companion does not respond while Resolve plays a timeline. Pause to carry on.
    - Tried with only one color file (LUT).
    - Companion goes online to check for a newer version of itself. You can switch that off.

    When DRS Companion is ticked, the setup (or **Settings**, after **Save**) downloads only the latest Companion (about 3 MB) from its own release page, so it is always the newest, runs it only when it matches the size and fingerprint GitHub publishes for it, and runs its setup without questions, with its Desktop icon ticked. Companion's setup then fetches ffmpeg (about 169 MB) if it is not there, and Python (about 33 MB) only if no Python it can use is found. A Companion of the same or a newer version is left untouched, and so is any Companion when the release page cannot be reached. While Companion is open it is not updated: close it first.
  - **Adobe Premiere Pro** opens Adobe Premiere Pro, a paid program you install yourself.
- **System Applications** shows only the items you ticked on the setup page. The typed questions ask whether you want it (skipping keeps it on), and then show all its items.
- Tick them on the setup page, or answer yes when the typed questions ask. To change your ticks later, open **Settings**.

## Adding more later

What you get is the basic version. Your answers in the setup decide which parts are switched on. You can add more whenever you like, and nothing here is required.

- **More keys and accounts.** Open **Settings** and answer the questions you skipped (see "How to change your answers or keys later").
- **More parts.** Each part, such as news, sports, the cinema and your calendar, switches on when you give it what it needs.
- **Backdrops.** Open **Settings** and pick a photo or a video for each place on the **Backdrops** step (see "Backdrops").

## Updates

The assistant keeps the free programs it uses (Node.js and its Python parts) up to date by itself, to close security holes. It does not ask first. After a Python update that needs it, it also downloads again the browser web search uses (a large download).

- An update can move Node.js to a newer version. Other programs on your laptop that use Node.js then use the newer one too.
- While it updates, the assistant stops for a few minutes and starts again. A Windows window may appear. Let it finish.
- If you do not want this, click **Cancel** in the setup window. The setup stops before anything is installed.

## How to remove it

1. Open **Settings** on your laptop.
2. Go to **Apps**, then **Installed apps**.
3. Find **Personal Assistant**, click the three dots, and choose **Uninstall**. **If you have two copies of the assistant**, Windows lists only the one you installed last, and that is the one this removes. Before you answer **Yes** in step 5, check the folder named in the question. If it is not the copy you meant, answer **No**: its program is removed, but your things in it are kept. The other copy stays on your laptop, but it is then no longer in the Windows list.
4. If programs the setup can put in are on your laptop, a list headed **Remove other programs too?** shows them: the web search's browser, the voice model, Reverse Engineer's tool, Ghidra, Java, DRS Companion, FFmpeg, Google Chrome, Node.js and Python. Other programs may use them too, so only the ones the setup itself put on are ticked; the rest say "was here before Setup, or not known", as does everything put on by a setup before 1.6.2. Reverse Engineer's tool is part of your assistant, so its line says that, by the name you chose, and it is ticked. If another copy of the assistant is still there, or the setup cannot be sure there is none, only Reverse Engineer's tool is ticked. Tick what you want removed for good, then click **Continue**. **Cancel** stops the uninstall.
5. It asks **Delete your own things too?** **No** keeps all of them. **Yes** deletes them for good. If the app is in your app data folder (AppData\Local), Yes deletes the whole folder with everything in it:
   - your settings and everything the assistant saved for you
   - your to-do list
   - your pictures and videos
   - your voice recording
   - your drone missions, with their photos and videos
   - your WhatsApp sign-in and the sign-ins in the assistant's own browser
   - any other file you put in that folder

   It also deletes your saved keys. Things you keep in other folders stay either way.

   If the app is anywhere else, Yes deletes the `data` and `config` folders (your settings and everything the assistant saved for you) and your saved keys. Your to-do list, pictures, videos, voice recording, drone missions and other files stay in the app's folder.

This removes the app, its icons and what Setup saved for itself (its saved progress, and choices an unfinished setup left in the Windows temp folder). The programs you ticked are removed in a small window that says each step. If one cannot be removed, the rest still goes on, and the end names it and says how to remove it yourself. A program you did not tick stays, and a silent uninstall removes none of them.

DRS Companion is its own app and runs on Python too. Close it before you remove it. If you keep it, keep Python. You can also remove it later from **Settings**, **Apps**, **Installed apps** (find **DRS Companion**).

## If something goes wrong

| What you see | What to do |
|---|---|
| The setup says no web browser could show the setup page | Nothing was installed. Install a web browser (for example Microsoft Edge or Google Chrome), choose it in Windows **Settings**, **Apps**, **Default apps**, then press **Install** again. |
| The setup says it could not start its setup page (Windows PowerShell did not start) | Nothing was installed. Press **Install** to try again. If it happens again, restart the laptop and run the setup file again. |
| The setup stops with a red message | Read what it says to try. Check your internet. Run the setup file again. It keeps your settings. |
| The setup says the web search's browser could not be downloaded | Setup tried three times and went on; everything else is set up. This browser is only the spare: web search uses it only when there is no Tavily key, the hourly or monthly limit is reached or Tavily fails. With a Tavily key saved, web searches still work and you can leave it. On some laptops the download fails whatever the internet connection (the download tool tries the IPv6 address first, and where the network's IPv6 does not work it gives up after 5 seconds, while the same file downloads normally in Windows). Setup then tries again with IPv4 only, which gets past it; if that also fails, running the setup file again will not fix it. Without a Tavily key, web search does not work there. |
| "Windows protected your PC" | Click **More info**, then **Run anyway**. |
| The setup says Chrome is not installed | Install Chrome from google.com/chrome, or let the setup install it when it asks. |
| The assistant's page does not open | Wait one minute. Then double-click your assistant's icon again. |
| It does not hear you | Check that your microphone is plugged in and turned on. Click **Allow** if Chrome asks to use the microphone. |
| It hears you but does not answer | You may have skipped your AI key, or typed a wrong one. Open **Settings** and add it. |
| The circle by the message box shows the turning globe, not your photo | Press G to swap between your photo and the turning globe; it remembers your last choice. With no photo, or one that will not load, the circle shows the globe and G does nothing. Add or change the photo on the **Backdrops** step in **Settings**. |
| The setup or Settings says DRS Companion is open, so it was not updated | Close DRS Companion. Open **Settings**, keep DRS Companion ticked and press **Save** to try again. |
| It says the DRS Companion download was not the published file, or could not be downloaded | The download was removed and nothing was run. Check your internet. Open **Settings**, keep DRS Companion ticked and press **Save** to try again. |
| It says Companion's setup did not finish (with a code and companion-setup.log) | The assistant is still installed. The log is in the data folder inside the app's folder. Close DRS Companion if it is open, then open **Settings**, keep DRS Companion ticked and press **Save** to try again. |
| It says DRS Companion's ffmpeg is missing, or its Desktop icon was not made | Run Companion's own setup file again (from Companion's release page; the message gives the address). That puts ffmpeg and the icon back. Settings leaves a Companion of the same or newer version as it is, so pressing **Save** again does not fix it. |
| The DRS Companion card says its shortcut was not found | Open **Settings**, keep DRS Companion ticked and press **Save**. If Companion is installed already, run Companion's own setup file again. |
| Nothing works | Restart your laptop and try again. If it still fails, find the file `install.log` in the `logs` folder inside the app's folder (see "Where the app's folder is") and send it to the person who gave you the app. The log never contains your keys. |
