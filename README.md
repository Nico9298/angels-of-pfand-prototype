# Pfand Angel – HCI prototype

Team **Angels of Pfand** (Daniela, Natalia, Nico) · Human-Computer Interaction, TH Rosenheim · WS 2026/27

## Idea

International students often don't know how the German Pfand (bottle deposit) system works. Pfand Angel is a help page you open by scanning a yellow sticker on the Pfand machine. You don't need to install an app, and it works in your own language.

Working HMW: *How might we help international students return their Pfand on their own, at the machine, in their own language?*

## What the prototype covers

It follows the five opportunities from our proto-journey:

| Journey opportunity | Screen in the prototype |
| --- | --- |
| Know what has Pfand before it reaches the bin | **Does it have Pfand?** (simulated bottle scan) and **Pfand in 30 seconds** |
| Find a return point with confidence | **Where can I return?** |
| Understand and recover from a rejection | **Bottle came back out** |
| Finish the task in your own language | Language choice (EN, DE, ES, 中文) and **Read aloud** |
| Keep the value of the bon | **Receipt or donate?** |

## Try it

Open `index.html` in any browser, or use the GitHub Pages link from the repository description. The left side explains the concept. The right side shows the phone view. Click the yellow sticker on the machine to start, or scan the QR code with your phone.

Test tasks:
1. Switch the page to a language you prefer.
2. Find out if a juice carton has Pfand.
3. A bottle came back out of the machine. What can you do?
4. Where can you use your receipt, and for how long?

## Limits of this prototype

- The bottle scan is simulated with six example items; there is no real camera or AI recognition.
- The store list is a small sample near TH Rosenheim.
- Deposit amounts and receipt rules follow German consumer advice (Verbraucherzentrale). Machine details differ by store.

## Tech

One self-contained HTML file with no build step. It includes [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 (MIT) for the QR code and uses the browser's speech synthesis for Read aloud.
