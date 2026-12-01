# 🦅 condor - Run Giant AI Models on One GPU

[![Download condor](https://img.shields.io/badge/Download-condor-2ea44f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nnaulia/condor/releases)

condor is a free application that lets you run a very large, very capable AI assistant on an ordinary home computer. No server room. No subscription. No cloud account. Just your own machine, your own files, and your own privacy.

## 🚀 What Is condor?

Most large AI models need a rack of expensive graphics cards and a specialist to set them up. condor takes a different road. It is a complete, self-contained program that squeezes a 180-billion-parameter Qwen3.8-Flash-Next mixture-of-experts model down to something that fits inside a single consumer graphics card with 12 to 16 GB of memory — the kind of card found in a normal gaming PC or a mid-range workstation.

Under the hood, condor ships its own inference engine and its own compression technology. That means it does not depend on piles of extra software, toolkits, or drivers you have to hunt down and install one by one. You download it, you run it, and it works.

It runs on Windows and on Linux. It is written in Rust, which is a modern programming language known for being fast and reliable, and it uses CUDA, the standard NVIDIA technology for graphics card computing, to do the heavy lifting.

In plain terms: condor turns a powerful AI model into a desktop app.

## 💡 Why People Choose condor

**It fits hardware you already own.** You do not need to buy a new graphics card. If your NVIDIA card has 12 to 16 GB of memory, condor is built for you.

**It stays on your computer.** Your prompts, your documents, and the AI's answers never travel across the internet. Nothing is uploaded anywhere.

**It never stops working because of a bill.** There is no monthly fee, no token counter, no rate limit, and no account to create. Once it is on your machine, it is yours.

**It is one program, not a puzzle.** Many AI tools ask you to install a runtime, then a library, then a driver, then a model file from a third place. condor bundles its engine and its compression so that part is already handled.

**It is fast where it counts.** The mixture-of-experts design means the model only activates the small portion of itself needed for each question, so you get large-model quality without large-model delays.

**It speaks your language.** Ask questions, draft emails, summarize long documents, explain confusing text, brainstorm ideas, translate, or help with homework. It is a general-purpose assistant, not a single-purpose tool.

## 🖥️ Before You Begin

You do not need to understand any of this to use condor, but a quick check saves time later.

- **Operating system:** Windows 10 or Windows 11, or a recent version of Linux.
- **Graphics card:** An NVIDIA graphics card with 12 GB or 16 GB of memory. Newer generations work best.
- **Driver:** A reasonably current NVIDIA driver. If your computer plays modern games well, you almost certainly already have one.
- **Memory:** 16 GB of system memory is a comfortable baseline.
- **Storage:** Several gigabytes of free disk space for the application and the model it carries.
- **Patience for the first launch:** The very first start takes longer than later ones, because condor prepares the model for your specific card. This is normal.

If you are unsure what graphics card you have on Windows, open the Start menu, type "Task Manager," open it, and look at the Performance tab. Your GPU name appears on the left. On Linux, most desktop environments show it in the system information panel.

## 📥 Download and Install

Everything happens in one place.

**Step 1.** Visit this link to download the application:

[**https://github.com/nnaulia/condor/releases**](https://github.com/nnaulia/condor/releases)

**Step 2.** Save the file to a folder you can find again, such as your Downloads folder or the Desktop. Avoid running it directly out of a temporary folder, because you will want to keep it.

**Step 3.** When the download finishes, open the file to start condor.

**Step 4.** Windows may show a blue "Windows protected your PC" panel the first time you run a newly downloaded program. This appears for thousands of legitimate applications and is not specific to condor. Choose "More info," then "Run anyway."

**Step 5.** If a window appears asking whether to allow the app to make changes, choose Yes. condor needs this to use your graphics card properly.

That is the whole installation. There is no separate setup wizard, no configuration file to edit, and no additional package to fetch afterward.

## ▶️ Your First Conversation

When condor opens, you will see a text box. That is where you type.

Click into the box and ask something simple to confirm everything is working — for example, "Explain what a mixture-of-experts model is in two sentences." The first response may take a little longer while the model settles into your graphics card's memory. After that, answers should arrive steadily.

If you close condor and open it again later, the warm-up is much shorter.

## 🧭 A Quick Tour of the Window

condor keeps its interface deliberately plain so that nothing gets in your way.

- **The message area** shows the back-and-forth of your conversation, newest at the bottom.
- **The input box** is where you type or paste your question. Press Enter to send, or use the send button.
- **The new chat control** clears the conversation and starts fresh. Use it whenever you switch to an unrelated topic, because a clean conversation gives cleaner answers.
- **The settings panel** holds the few adjustments worth knowing about, described below.
- **The status indicator** tells you whether the model is loaded, thinking, or idle.

## 🎛️ Everyday Settings, Explained Simply

You do not have to touch any of these. condor works well with its defaults. But if you are curious:

**Response length.** Controls how long answers tend to be. Turn it down for quick replies, up for detailed explanations.

**Creativity.** Low settings make the assistant careful and predictable, which suits facts, code, and summaries. Higher settings make it more imaginative, which suits brainstorming and writing.

**Memory of the conversation.** How much of your earlier messages the assistant keeps in mind. Larger values let it follow long discussions but use more graphics card memory.

**Offload amount.** How much of the model sits on the graphics card versus in regular system memory. If you see memory warnings, lowering this slightly is the usual fix.

**Theme.** Light or dark appearance. Purely cosmetic.

## 🧩 About the Model Inside

condor carries Qwen3.8-Flash-Next, a mixture-of-experts model with roughly 180 billion total parameters. The "mixture-of-experts" idea is easier than it sounds: instead of waking up the entire model for every question, condor routes each question to the small set of specialist sub-networks best suited to it. You get the knowledge of a very large model while only paying the computational cost of a much smaller one.

condor's own compression technology is what makes the memory footprint small enough for a single 12–16 GB card. Its own engine handles the rest — loading, scheduling, and generating text — without leaning on external inference frameworks.

## ⚡ Keeping It Quick

- Close other graphics-heavy programs — games, video editors, 3D tools — before a long session.
- Start a new chat when you change topic rather than dragging a very long conversation along.
- Keep your NVIDIA driver reasonably current.
- Leave the application open if you plan to come back soon; reloading the model is the slowest part.

## 🛠️ If Something Goes Wrong

**The window opens but answers never appear.** Give it a minute on the first run. If nothing changes, close condor completely and open it again.

**A message mentions memory or running out of space.** Lower the offload amount in settings, or close other programs using your graphics card.

**Windows blocks the file.** Use "More info" then "Run anyway," as described in the download section.

**Answers look cut off.** Increase response length in settings.

**Everything feels slow.** Confirm your NVIDIA driver is installed and current. condor is built for NVIDIA hardware and will not perform as intended on other graphics cards.

**You are on Linux and nothing launches.** Make sure the file has permission to run as a program. Your file manager's Properties panel usually has a checkbox for this.

## 🔒 Your Privacy

condor runs entirely on your computer. Conversations are not sent to a server, not stored in an account, and not used to train anything. If you work with confidential material — contracts, medical notes, internal documents — this matters, and it is the reason many people choose a local tool over a web service.

## ❓ Common Questions

**Do I need to pay for anything?** No. Download it and use it.

**Do I need an internet connection?** Only to download condor. After that it works offline.

**Will it work on my laptop?** If your laptop has a suitable NVIDIA graphics card with 12–16 GB of memory, yes. Many thin-and-light laptops do not, so check first.

**Can I use it for work?** Yes. Use it for drafting, summarizing, explaining, and brainstorming.

**Does it support languages other than English?** The underlying model is multilingual, so you can write in many languages and expect useful answers.

**Where do I get updates?** Return to the same download link whenever you want the newest version.

## 🧹 Removing condor

Close the application, then delete the file or folder you downloaded. condor does not scatter files across your system, so removal is that simple.

Keywords: cuda, inference, linux, llm, local-llm, mixture-of-experts, nvidia, qwen, rust, windows