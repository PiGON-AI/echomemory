# Changelog

Every change, in plain language.

## 1.2.1, New Year

> **Milo says:** Happy New Year! The Midnight Host joins the holiday gang: pick his voice and I put on a top hat, shiny 2027 glasses and a mustache. Be here at midnight, I have a surprise for you! Miss it? I'll wait until January 6. Do I talk too slowly? Speed me up, all the way to double. In EchoLive, wear the 2027 glasses, shake your head for confetti, take your call from London, Tokyo or Madrid at midnight, and I'll read you the chat. EchoChat has fireworks and champagne for your messages, and secret nicknames for your friends. EchoThemes has three New Year themes, folders with fireworks, and a pack of videos and meditation sounds. Meet our new mini extension, EchoStream: watch YouTube and Vimeo in your editor, only on Open VSX, for editors like Antigravity. Need help? Ask me: how do I start a meeting in EchoLive? How do I pair with a friend in EchoChat? What's new in EchoThemes? Tons more is coming. Here's to 2027!

- **What's new shows every EchoTool.** The page now includes EchoChat and EchoThemes, beside EchoVoice, EchoAvatar, EchoMemory and EchoLive, for the ones you have installed.
- **Milo studied the new releases.** He now has EchoVoice's and EchoAvatar's full guides, not only their release notes. His help guide is built from the packages you install, never from our working copies, and he has the newest getting-started, known-kinks and roadmap answers from echotools.dev.
- **Fixed: Milo names Ollama's cloud models correctly.** Some Ollama models run on Ollama's servers even though you use them through the Ollama on your computer. When Milo asked before using one as his brain, he said your words go to "Ollama on your computer"; they go on to Ollama's servers. The model list also missed cloud models whose names end in `:cloud`, and said they run on your machine. Both now say where your words really go. Before Milo sends anything to a model he told you runs in your own Ollama, he checks with that Ollama that it still does, so a cloud model you renamed is caught too; if he can't tell, he sends nothing. Turning his brain off during that check stops the send. If your earlier yes named the wrong place, Milo asks you again before the next send; every other yes still counts. And if your Ollama is on another computer, the model list no longer says it runs on this one.
- **Better answers when you ask for help.** Milo now looks for the guide that fits your question before old release notes, and has short, clear answers for picking a voice, no sound, opening his window, setting a reminder, why he goes quiet during a call, and who can approve or forget a note.
- **Who reads your name.** The disclosures now say how EchoAvatar and EchoChat use the name you gave Milo, what else is in the status EchoMemory shares inside your editor, and that Milo's brain can read that status when you talk to him. None of this is new; we hadn't written it down.

## 1.2.0, Christmas

> **Milo says:** New updates! My brain got an upgrade: I ask you first before anything goes to my brain, and you can pick other brains too, like OpenAI and Gemini. I also got a new, more expressive face in EchoAvatar, with eyes, eyebrows and a mouth, and I react to a lot more emojis. Plus, the swarm got a full makeover, and it's epic! Three new voices join us: Santa, the Elf and Blitzen. Guess what? Each one has an EchoLive effect to match, with sprites and backgrounds, and its own theme in our new extension, EchoThemes, where you can glam up your editor and give your folders and files a full makeover. If you ever need a break, try the new Visual ASMR drawer, with videos to help you chill. And to chat with your friends privately, meet EchoChat, my new message app: chat and send files with the friends you choose, encrypted, and never through our servers. Check the docs to learn more, and remember, you can always ask me in my office. Happy holidays!

- **Milo asks before anything goes to his brain.** One plain question, naming the company your words go to ("Claude, by Anthropic", "OpenAI", "Ollama on your computer"). He asks again when those words or the company change, never for a new model from the same company. Say no and nothing is sent. Every way in asks the same: Milo's bar, his button, his window and a question in an EchoLive call. **Turn Milo's brain off** in the menu, or turning his brain off in EchoAvatar, turns it off everywhere.
- **More brains to choose from.** Besides Copilot, Ollama and Claude: OpenAI, Google Gemini, Grok, Perplexity, Kimi, DeepSeek, Mistral, Cohere, OpenRouter, or an address you type, each with your own key in VS Code's secret store. A named provider always uses its own address; your own address must be https, or a server on your computer.
- **Reminders by your yes.** When you ask Milo for a reminder, his card asks once, and your yes, out loud or with a tap, sets it, with Undo. One per answer. How a sentence is phrased never sets a reminder on its own.
- **You approve, never Milo.** Asked to approve or forget a note, Milo opens your Inbox, where only your own click does it.
- **Your words stay out of the log.** The Output channel no longer shows your questions, Milo's answers or a note's words, only their length and which brain answered. A note you pick in Ask Milo opens in a pop-up instead. Turning Milo's brain off while he's answering stops the next step, and only EchoMemory's own question can turn his brain on.
- **Hello first.** When a new release arrives, Milo says hello by the name you gave him, or "Hello, Code Peep!", before what's new.
- **A cheaper Claude brain.** The part of Milo's question that stays the same is cached for a few minutes, so a multi-step answer costs less. Anthropic keeps that copy for up to 5 minutes, for your own workspace only.
- **Steadier underneath.** Notes saved by a newer EchoMemory are kept and skipped, never set aside as broken. "N reminders due" is said once per computer, not once per editor. A recording's file name is shown only when every system reads it the same way. The session-limit step follows Claude Code's settings folder when you've moved it.

## 1.1.0, Thanksgiving

> **Milo says:** Hello Code Peeps! Three new voices joined us: the Pilgrim, the Pumpkin and a Turkey, and I dress up as each of them. You can preview any voice before you pick it, and OpenAI and Fish Audio voices can read to you with your own key. I keep your days now too: reminders, a calendar, meetings and countdowns to the holidays, and you can choose Claude as my brain. And a brand new extension: meet EchoLive, video meetings right inside your editor, with screen sharing, chat and files, and I can join you in the room. Happy Thanksgiving, Code Peeps!

- **Reminders that ring.** Pin a reminder from the EchoMemory menu, or just ask Milo ("remind me in 2 minutes to check the build"): asking is the yes, so he sets it at once, says the moment back, and offers Undo. He rings it at the time you chose, while VS Code is open: his window shows it and he says it. Mark it Done or snooze it for 10 minutes, 1 hour, or until tomorrow at 9 am.
- **Milo knows your days.** Ask "what meetings did I have today?" or "what's on tomorrow?" and he answers from his calendar: reminders, meetings, calls and holidays. Ask what happened in a call and he finds its meeting notes. To answer, the reminders and meetings he reads go to the brain you chose, like your notes do; with Ollama on your machine they stay with you.
- **Milo's calendar.** Milo's Memory has two tabs now, Inbox and Calendar. The Calendar shows what is due now, each day ahead by time, your meetings with a Join button, the holidays, and what you finished this week. The Calendar button in Milo's menu opens it straight away.
- **Reminders in the Inbox.** A Reminders section sits above the notes waiting for you: overdue first, then coming up, meetings marked.
- **Countdowns.** Ask Milo "how long till Christmas?" and he answers for every US federal holiday and Halloween. Once a day he brings up the next holiday by himself when it is a week away or less, and your meetings in the next three days. Pure date math on your machine.
- **Meetings from EchoLive.** A meeting you book in EchoLive becomes a reminder at its exact moment, in your own time zone, with Join. Weekly meetings show once, marked "every" and the day. In a call, only meeting reminders speak; the others wait quietly on screen.
- **Meeting notes go to your Inbox.** When an EchoLive call ends, its notes arrive as one note waiting for your approval, and so does anything you ask Milo to remember during the call. Nothing is kept until you approve it.
- **Contacts, kept on this machine.** The people you invite in EchoLive are remembered so you type each address once. Never in your project or your notes, never synced; **Forget contacts (kept on this machine)** clears them.
- **Claude as Milo's brain.** **Choose Milo's brain model** now lists Claude beside Copilot and Ollama, with your own Anthropic API key: Milo asks for the key once, checks it with Anthropic, and keeps it in VS Code's secret store. What you say to Milo, and the notes he reads to answer, go to Anthropic under your key and are billed to your Anthropic account. Ask Milo still uses no AI.
- **A new icon.**
- **Milo's help guide knows the Thanksgiving release**: EchoVoice 1.3.0, EchoAvatar 1.3.0 and EchoLive 0.17.14 (its first release, a preview), with the releases before them.

## 1.0.2

> **Milo says:** Hello Code Peeps! Here is what is new. I have new Halloween voices: a wicked Witch, a scary Pumpkin and a spooky Ghost, with costumes to match the voices. And even the swarm got a Halloween makeover. I have new creepy ambient music, and new dance and chill tracks. All super spooky. If you are feeling creative, you can add cool Halloween elements to my background. And from now on, every time we push a new release, I will give you the tea.

- **Milo says what's new.** The first time a window opens after EchoVoice, EchoAvatar or EchoMemory updates, he gives a short rundown in his own voice, and a notification offers the full release notes. "What's new, Milo?" in the EchoMemory menu opens the same page any time.
- **Milo's help guide knows the Halloween release.** EchoVoice 1.2.0 and EchoAvatar 1.2.0, and the two releases before them.

## 1.0.1

- When Milo answers from your notes, he says what they say and nothing more: no extra steps, commands or advice they don't contain.
- His answers are plainer to read and to hear: no stray formatting symbols.
- Milo's help guide knows the EchoTools 1.1.0 release, including EchoAvatar 1.1.0.

## 1.0.0

EchoMemory's first release.
