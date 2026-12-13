# Kavach: On-Device AI Guardian Against UPI and Call Scams

**Team Neurobots** · Lead: Shreyas Gowda G.S · Track: FinTech and Commerce · iQOO Builders Cup, India Edition

> One line: Kavach stops UPI and phone scams before you tap "Pay", on the phone, in your own language.

**Pitch deck (12 slides):** [PDF](deck/kavach-deck.pdf) · [PowerPoint with speaker notes](deck/kavach-deck.pptx) · [editable HTML source](deck/kavach-deck.html)

## Status
| Item | State |
|---|---|
| Idea, architecture, demo plan | Done (this document and the deck) |
| Android app (QR guard, call guard, trust layer) | **Not started yet.** The build starts after Round 1; the order is in section 5. |
| Datasets and accuracy numbers | None yet. Nothing in this repo claims measured accuracy. |

## 1. Problem
First-time digital payers, seniors and small shopkeepers lose money to three patterns:
- **Tampered shop QR codes**: a sticker over the genuine QR routes the payment to a fraudster.
- **Collect-request traps**: the victim "approves" what they think is money coming in.
- **"Digital arrest" and fake-officer calls**: a caller poses as police, CBI or a bank and pressures the victim into paying or sharing an OTP or screen.

Warnings usually arrive after the money has gone. Most tools are English-only or need the cloud.

## 2. Solution
Kavach is an Android app that acts as a guardian at the moment of risk. It warns; it never blocks or handles payments.

| Feature | Phone capability | AI |
|---|---|---|
| QR vs signboard check | Camera | ML Kit barcode + text recognition, name-similarity score |
| Call-scam detection (speaker mode) | Microphone | On-device ASR (Vosk / Whisper-tiny) + TFLite coercion classifier |
| Spoken warning in Hindi, Kannada, English | Speaker | Android TTS |
| Collect-request / SMS explainer | Notifications, SMS | Rule + small classifier |
| Signed threat-list updates | Network | ML-DSA signatures (post-quantum), hybrid X25519 + ML-KEM channel |

## 3. Why the phone is central
Camera, microphone and the AI models all run on the iQOO phone. It works on weak networks and call audio never leaves the device.

## 4. Architecture
```
Camera -> QR decode ----------> payee VPA/name --+
       -> signboard OCR ------> shop name --------+--> Risk engine --> spoken + visual warning
Mic -> on-device ASR -> scam-script classifier ---+     (green / amber / red + reason)
SMS / notification -> collect-request parser -----+
Signed threat list (ML-DSA) --------------------> bad-VPA list
```

## 5. MVP and roadmap
- **MVP (build first):** QR + signboard check, call-scam detector with spoken warning, risk screen.
- **Next:** signed updates (ML-DSA), trusted-contact alert, collect-request explainer.

## 6. Feasibility and honesty notes
- Built with standard Android tooling: Kotlin, ML Kit, Vosk / whisper.cpp, TFLite, Android TTS.
- Android restricts third-party call recording, so call detection uses speaker mode or a user-started "scan this call" mode.
- The scam-script classifier will be trained on a labelled synthetic and consented dataset. Accuracy will be reported on that dataset, not claimed for real calls.
- Privacy: on-device processing, no audio stored, explicit consent screen.
- Kavach is a safety aid, not a payment app; it does not touch UPI PINs.

## 7. Impact
Protects first-time payers, seniors and small merchants at the moment of risk, in their own language.

## 8. Demo plan (3 minutes)
1. Problem in one example.
2. Scan a genuine QR (green), then a tampered QR whose payee does not match the signboard (red), with a spoken warning.
3. Play a "fake officer" call on speaker; Kavach interrupts with a warning.
4. Show the offline run and a rejected tampered threat-list update.
