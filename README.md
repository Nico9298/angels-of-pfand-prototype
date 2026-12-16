# Pfand Angel – HCI prototype

**Live prototype:** https://raw.githack.com/Nico9298/angels-of-pfand-prototype/main/index.html

Team **Angels of Pfand** (Daniela, Natalia, Nico) · Human-Computer Interaction, TH Rosenheim · WS 2026/27

## Idea

International students often don't know how the German Pfand (bottle deposit) system works. Pfand Angel is a voice assistant you open by scanning a yellow sticker on the Pfand machine (our concept 2: audio input). You ask your question out loud in your own language and hear the answer. You can also type or tap. You don't need to install an app.

Working HMW: *How might we help international students return their Pfand on their own, at the machine, in their own language?*

## What the prototype covers

It follows the five opportunities from our proto-journey:

| Journey opportunity | Screen in the prototype |
| --- | --- |
| Know what has Pfand before it reaches the bin | **Does it have Pfand?** (camera view, simulated recognition) and **Pfand in 30 seconds** |
| Find a return point with confidence | After a scan: nearest machines that take this item. **Where can I return?** with map and filter by bottle type |
| Understand and recover from a rejection | **Bottle came back out**, with the most likely reason for the scanned item first |
| Finish the task in your own language | **Ask by voice** (speech input, spoken answer), language choice (EN, DE, ES, 中文) and **Read aloud** on every page |
| Keep the value of the bon | **Receipt or donate?** |

## Three ways to find Pfand Angel

1. **Sticker** next to the bottle opening (shown on the start page).
2. **Machine display** (`display.html`): the machine shows the code on its own screen, in an idle state and after a bottle was rejected.
3. **Cardboard standee** (`standee.html`): our mascot Pfandi holds the code up next to the machine. A1 portrait, printable.

## Try it

Open `index.html` in any browser, or use the live link at the top. The left side explains the concept. The right side shows the phone view. Click the yellow sticker on the machine to start, or scan the QR code with your phone.

Test tasks:
1. Switch the page to a language you prefer.
2. Ask by voice: "Where can I return a beer bottle?"
3. Find out if a juice carton has Pfand.
4. Scan a glass beer bottle. Which machine nearby takes it?
5. A bottle came back out of the machine. What can you do?
6. Where can you use your receipt, and for how long?

## User test

`test.html` holds a short test plan in English and a survey form for the note taker: five think-aloud tasks with success, time and the Single Ease Question (SEQ), then UMUX-Lite, two questions on language and voice, the preferred way to ask and two open questions. Results are summarised on the page and can be exported as CSV. Answers stay in the browser of the device you use until you export them.

## Limits of this prototype

- The camera opens, but recognition is simulated (Wizard of Oz): the tester taps the item they hold. There is no real AI recognition.
- The store list is a sample of four stores near TH Rosenheim. What the Lidl in Pichlmayrstraße accepts comes from our visit; the other stores are assumed. Distances are straight-line from TH Rosenheim.
- Deposit amounts and receipt rules follow German consumer advice (Verbraucherzentrale). Machine details differ by store.

## Tech

Plain HTML files with no build step. `qrcode.js` is [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 (MIT), used for the QR codes and uses the browser's speech synthesis for Read aloud.

## Usability review (Nielsen's 10 heuristics)

Checked on 16 Dec 2026 before the presentation. What we changed:

| Heuristic | Finding | Change |
| --- | --- | --- |
| 1 Visibility of system status | No feedback while the app listens | Microphone turns red and pulses, status text "Listening… speak now", live transcript "You said: …" |
| 2 Match with the real world | The machine shows German text | Guide explains "Bitte Leergut einlegen"; receipt screen explains "Pfandbon" and "Spende" in every language |
| 3 User control and freedom | Voice could not be stopped | Tap the microphone again to stop; back button on every screen |
| 4 Consistency and standards | Mixed labels ("Start"/"Home"), emoji icons, page title repeated in header and page | One label "Home", one SVG icon set, header shows only brand, back and language; one heading per page |
| 5 Error prevention | "No Pfand" shown in error red; "Where can I…" was read as "can" | Neutral grey for "no deposit", red only for real problems; voice keywords tuned |
| 6 Recognition rather than recall | Language button showed only a code | Globe icon plus code; example questions shown under the microphone |
| 7 Flexibility and efficiency | Only tapping | Three ways to the same answer: speak, type, tap; "Ask by voice" and "Read aloud" fixed at the bottom of every page |
| 8 Aesthetic and minimalist design | Header crowded, titles wrapped to three lines | Header reduced, actions moved to a bottom bar within thumb reach |
| 9 Recognise and recover from errors | No message when speech fails | Clear messages when the question is not understood or voice input is blocked, with example questions to try |
| 10 Help and documentation | Was already covered | "Pfand in 30 seconds", step-by-step guide, rejection reasons |

Standards: body text 16 to 17 px, nothing below 14 px in the app; text contrast at least 4.5:1 (WCAG AA), the green result was darkened for this; touch targets at least 44 × 44 px; meaning never shown by colour alone (icon and text on every result); the page heading gets focus after each step for screen readers; animations are off when the system asks for reduced motion.

Voice input uses the browser's Web Speech API. It works in Chrome, Edge and Safari; Firefox shows the type-in fallback.
