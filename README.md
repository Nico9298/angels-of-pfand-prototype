# Pfand Angel – HCI prototype

**Live prototype:** https://raw.githack.com/Nico9298/angels-of-pfand-prototype/main/index.html

Team **Angels of Pfand** (Daniela, Natalia, Nico) · Human-Computer Interaction, TH Rosenheim · WS 2026/27

## Idea

International students often don't know how the German Pfand (bottle deposit) system works. Pfand Angel is a help page you open by scanning a yellow sticker on the Pfand machine. You don't need to install an app, and it works in your own language.

Working HMW: *How might we help international students return their Pfand on their own, at the machine, in their own language?*

## What the prototype covers

It follows the five opportunities from our proto-journey:

| Journey opportunity | Screen in the prototype |
| --- | --- |
| Know what has Pfand before it reaches the bin | **Does it have Pfand?** (camera view, simulated recognition) and **Pfand in 30 seconds** |
| Find a return point with confidence | After a scan: nearest machines that take this item. **Where can I return?** with map and filter by bottle type |
| Understand and recover from a rejection | **Bottle came back out**, with the most likely reason for the scanned item first |
| Finish the task in your own language | Language choice (EN, DE, ES, 中文) and **Read aloud** |
| Keep the value of the bon | **Receipt or donate?** |

## Three ways to find Pfand Angel

1. **Sticker** next to the bottle opening (shown on the start page).
2. **Machine display** (`display.html`): the machine shows the code on its own screen, in an idle state and after a bottle was rejected.
3. **Cardboard standee** (`standee.html`): our mascot Pfandi holds the code up next to the machine. A1 portrait, printable.

## Try it

Open `index.html` in any browser, or use the live link at the top. The left side explains the concept. The right side shows the phone view. Click the yellow sticker on the machine to start, or scan the QR code with your phone.

Test tasks:
1. Switch the page to a language you prefer.
2. Find out if a juice carton has Pfand.
3. Scan a glass beer bottle. Which machine nearby takes it?
4. A bottle came back out of the machine. What can you do?
5. Where can you use your receipt, and for how long?

## Limits of this prototype

- The camera opens, but recognition is simulated (Wizard of Oz): the tester taps the item they hold. There is no real AI recognition.
- The store list is a sample of four stores near TH Rosenheim. What the Lidl in Pichlmayrstraße accepts comes from our visit; the other stores are assumed. Distances are straight-line from TH Rosenheim.
- Deposit amounts and receipt rules follow German consumer advice (Verbraucherzentrale). Machine details differ by store.

## Tech

Plain HTML files with no build step. `qrcode.js` is [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 (MIT), used for the QR codes and uses the browser's speech synthesis for Read aloud.
