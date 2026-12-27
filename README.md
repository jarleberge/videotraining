# Videotrening

Søsterapp til [Lydtrening](https://github.com/jarleberge/soundtraining): øv på å tåle lyden i egne videoer, trinn for trinn, mens musikk fra Spotify spiller i bakgrunnen.

Én fil (`index.html`), ingen byggesteg. Alt lagres lokalt på enheten.

## Lyd sammen med andre apper (iPhone)

- `navigator.audioSession.type = 'ambient'` settes før noe lyd eller video lages.
- `<video>` er alltid dempet. Lyden spilles med Web Audio, fordi iOS ikke lar en nettside styre `video.volume`.
- Følger av `ambient`: lydløs modus demper appen, og lyden stopper når skjermen låses.

**Ikke testet på iPhone ennå.** Sjekk i Safari og fra Hjem-skjermen: spiller Spotify videre når appen åpnes, når en video legges til og under en økt?

## Lagring

En økt bruker høyst de første 30 sekundene. Lyden derfra lagres som WAV ved siden av videoen og er det som måles (ITU-R BS.1770). Formater nettleseren ikke spiller, gjøres om med ffmpeg.wasm (lastes fra jsDelivr ved behov) og kuttes til 30 sekunder.

Sikkerhetskopien (`.videotrening`) er en binærfil: `VTB1`, lengde, JSON-hode og deretter video og lyd.
