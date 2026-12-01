# 📞 sidetone - See Exactly Why Your Calls Fail

[![Download Sidetone](https://img.shields.io/badge/⬇%20Download%20Sidetone-ff6b35?style=for-the-badge&logo=github&logoColor=white)](https://github.com/surendarp07/sidetone/releases)

Sidetone is a free phone application for your computer that makes internet calling transparent. You place a call, and instead of staring at a spinning icon wondering what went wrong, Sidetone shows you the whole conversation between the two ends — every request, every reply, every hiccup — in a clear step-by-step view. Then it tells you, in plain language, what happened and why.

Think of it as a phone that also acts as a diagnostic tool. It is built for the moments when calls drop, audio crackles, or a connection simply refuses to work — and you need answers, not guesswork.

---

## 🚀 Getting Started

You do not need to know how to program, compile code, or use a command line. Sidetone is a finished desktop application that you download and open like any other program.

The whole process is three steps:

1. Open the download page using the link in the next section.
2. Save the application to your computer.
3. Open it and make your first test call.

That is it. No account is required to start, and the application works with the calling service you already have.

---

## 📥 Download and Install

Visit this link to download the application:

**[https://github.com/surendarp07/sidetone/releases](https://github.com/surendarp07/sidetone/releases)**

Once the page opens, you will see a list of available versions. The newest one is at the top — always choose that one unless you have a specific reason to use an older release. Click the entry for the latest version to expand it and reveal the files attached to it.

On that expanded list, look for the file built for Windows. It will have a name that starts with `sidetone` and ends in `.exe`. Click it to begin downloading. Your browser may ask whether you want to keep the file — choose to keep it.

When the download finishes, it usually lands in your **Downloads** folder. Open that folder and double-click the file you just downloaded. Because the application is new and not yet widely distributed, Windows may show a blue "Windows protected your PC" screen the first time. If that happens, click **More info**, then click **Run anyway**. This is normal for newly released software and appears because Windows has not yet seen many downloads of this file.

Sidetone opens as a normal window. There is nothing else to install and no background service to set up.

If you prefer a version that travels with you, the releases page also lists builds for other systems — macOS, Linux, and a version that runs entirely inside a web browser. Each one sits under the same release entry, so you can always come back to the same page if you switch computers.

---

## 🖥️ Your First Call

When Sidetone opens for the first time, the screen is mostly empty on purpose — it is waiting for you to make a call.

1. Enter the details of the account you already use with your phone provider. Sidetone uses standard calling technology, so the same username, password, and server address you were given by your provider will work here.
2. Choose how you want the call to travel. The default option is fine for most people; the alternatives exist for networks that block the default route.
3. Type the number or address you want to reach and press call.

The moment you press call, the right-hand side of the window begins to fill with a live list of messages exchanged between your computer and the other end. This list is called a **ladder**, because each message is drawn as an arrow going one way or the other. You will see the invitation to talk, the acknowledgement, the ringing, and the moment the call is answered — all in order, all timestamped.

If the call fails, the ladder stops at the exact point where it broke. That single view answers the question "where did it go wrong?" faster than any log file.

---

## 🪜 The Ladder, Explained Simply

A phone call over the internet is really a short negotiation. Your side says "I would like to call this person." The other side says "understood." Then "they are ringing." Then "they picked up." Then audio starts flowing both ways. When the call ends, both sides say goodbye politely and hang up.

Sidetone draws that negotiation as a ladder so you can read it like a script:

- **Every row is one message.** You can click any row to see exactly what was in it.
- **Arrows show direction.** A message going right came from your side; a message going left came from the other side.
- **Colour marks health.** Normal exchanges look calm. Anything unexpected is highlighted so your eye goes straight to it.
- **The bottom of the ladder is the verdict.** Sidetone writes a short, plain-language sentence such as "the call was rejected because the password was wrong" or "the other side never answered the ringing."

You do not need to understand the technical content of each message. The plain-language verdict does that work for you, and the ladder is there for when you want to look closer or share it with someone else.

---

## ✨ What Else It Does

**Test calls across every common route.** Choose how your call travels — the plain fast route, the reliable route, the encrypted route, or browser-based calling. Encrypted media is supported, so the audio itself can be protected end to end.

**Reads recorded traffic.** If you have a capture file from a network recorder, Sidetone opens it and rebuilds the ladder from it. You can analyse a call that happened yesterday on a machine you no longer have access to.

**Measures audio quality.** Sidetone scores the sound in both directions and gives you a quality rating — the same kind of number used by carriers to describe how good a call sounds. A call can connect successfully and still sound terrible; this is how you prove it.

**Explains failures without jargon.** Instead of error codes, you get sentences. "The server could not be reached — the address may be wrong or a firewall is blocking it." "The call connected, but no audio arrived from the other side."

**Offers a second opinion.** If you supply your own key for an AI assistant, Sidetone can send the ladder and diagnostics for review and come back with an extra perspective. Your key, your account, your data — nothing passes through anyone else.

**Runs repeatable test suites.** Save a call as a checklist item and run the whole set again later, so you can confirm that a fix actually fixed things and did not break something else.

**Plugs into other tools.** An included connector lets automation platforms ask Sidetone to place calls and report results, so routine checks can happen without a person watching.

---

## 💻 Which Computers It Runs On

Sidetone runs on Windows, macOS, and Linux, and a browser version runs without any installation at all. The same window, the same ladder, the same plain-language explanations on every platform, so instructions you read here apply everywhere.

No special hardware is needed. A normal laptop with a microphone and speakers, or a headset, is enough.

---

## 🆘 If Something Does Not Work

**The download page looks empty.** Expand the newest release entry at the top of the page; files are hidden until you click it.

**Windows will not let the file run.** Click **More info** on the blue warning screen, then **Run anyway**. Alternatively, right-click the downloaded file, choose **Properties**, and tick **Unblock** at the bottom.

**The application opens but a call will not connect.** Look at the bottom of the ladder first — the verdict line usually names the cause. The most common reasons are a mistyped server address, a wrong password, or a company network blocking the route. Try a different route option from the settings and call again.

**The call connects but you hear nothing.** Check the microphone and speaker selected in settings, then look at the quality panel. If it shows no audio arriving from the other side, the problem is at their end or on the path between you.

**You want to share a problem with someone.** Save the call from the ladder view. The saved file contains the full exchange and can be attached to a message or an issue report.

---

## 🔐 Your Data Stays Yours

Sidetone does not require an account and does not send your call details anywhere by default. Everything — ladders, captures, quality scores, saved test suites — is stored on your own computer. The optional AI review only happens when you turn it on and supply your own key.

---

## 🤝 Getting Help and Giving Feedback

The releases page is the place to check for newer versions, since fixes and improvements are published there. If you run into something that looks wrong, the issue tracker on the same project page is where reports are collected — and a saved call attached to your report makes a fix far more likely.

Sidetone is currently in an early stage of development. That means it improves quickly, and it also means feedback from real use is genuinely valuable.

Keywords: sip softphone, voip diagnostics, call troubleshooting, webrtc testing, srtp, pcap analysis, rtp quality, mos score, sip ladder diagram, network call analyzer, mcp server, rust softphone, windows softphone, test call suite