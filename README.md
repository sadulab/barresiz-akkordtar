# Барресіз аккордтар / Barre-free chords

Әннің MP3 файлынан тональдықты, темпті және аккордтарды анықтап, капо арқылы барресіз гитара формаларын ұсынатын сайт. Бүкіл талдау браузердің ішінде жасалады, ешқандай API қолданылмайды.

A site that detects the key, tempo and chords of a song from its MP3 file and suggests barre-free guitar shapes using a capo. All analysis runs in the browser, with no API.

## Қалай жұмыс істейді / How it works

FFT → HPSS (гармония/соққы бөлу) → жарты тондық хрома → темп пен соққылар → Krumhansl–Schmuckler тональдығы → 24 аккорд үлгісімен салыстыру → Viterbi тегістеу → капо таңдау.

## GitHub Pages арқылы іске қосу / Deploy

1. Осы файлдарды жаңа репозиторийге жүкте (`main` тармағы).
2. **Settings → Pages → Source** бөлімінде **GitHub Actions** таңда.
3. Сайт мына мекенжайда ашылады: `https://<username>.github.io/<repo>/`.
