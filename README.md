# 😹 Lach nicht!

**Tür 5** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Samstag, 5. Dezember 2026 · Minigame

> Wer beim Katzen-Chaos zuerst lächelt, verliert.

## MVP / PoC

- [x] Kamera-Freigabe, MediaPipe Face Landmarker (Blendshape `mouthSmile`)
- [x] 3 s Kalibrierung auf neutrales Gesicht
- [x] Zufällige Katzen-Gags aus Emoji/CSS-Animationen mit WebAudio-Geräuschen
- [x] Lächeln über Schwelle → «Verloren» mit Zeit
- [x] Highscore lokal

**Fertig, wenn** Das Spiel erkennt ein Lächeln zuverlässig und stoppt.

## Optionale Ziel-Funktionen

- [ ] Zwei Gesichter gleichzeitig (Duell)
- [ ] Schwierigkeitsstufen
- [ ] Foto vom Lach-Moment (nur lokal)
- [ ] Eigene Gag-Pakete

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1.5h
- Technik: cam, ml · Risiko: Modell-Download, Kamera, Licht
- Ähnlichster bekannter Titel: 60% «Try Not to Laugh»-Apps

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): Vibe Code (mistral-large-4-0), umgesetzt auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Bester Prompt: PROMPT.md unverändert
- Link: https://24times26.github.io/05-lach-nicht/
