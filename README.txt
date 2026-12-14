VOICE X v0.1 — web/PWA starter
================================
Obsah:
- index.html: kompletné rozhranie a aplikácia
- manifest.webmanifest: inštalačné metadáta PWA
- service-worker.js: základná cache pre offline otvorenie aplikácie

Spustenie:
1. Rozbaľ ZIP.
2. Na počítači môžeš otvoriť index.html priamo pre textové funkcie.
3. Pre mikrofón a inštaláciu PWA publikuj celý priečinok na HTTPS hostingu (napr. GitHub Pages, Netlify alebo vlastný server).
4. Na Androide otvor HTTPS adresu v Chrome, povoľ mikrofón a v menu zvoľ „Pridať na plochu“ / „Inštalovať aplikáciu“.
5. Na Windows použi Chrome alebo Edge a v adresnom riadku zvoľ inštaláciu aplikácie, ak ju prehliadač ponúkne.

Aktuálne funguje:
- Hlasové rozpoznávanie cez SpeechRecognition/Web Speech API, ak ho prehliadač podporuje.
- Prepis, kopírovanie, ukladanie a história v localStorage.
- Osobný slovník, jazykové nastavenia, svetlý/tmavý režim.
- Lokálne textové úpravy, export/import JSON.
- PWA manifest a service worker cache.

Dôležité obmedzenia:
- Toto je prvá funkčná webová verzia, nie natívna Windows/Android aplikácia.
- Web Speech API nie je podporované všade a môže posielať zvuk poskytovateľovi prehliadača; nepovažuj ho za offline engine.
- Offline hlasové rozpoznávanie, cloudová synchronizácia medzi zariadeniami, AI preformulovanie/preklad a systémová klávesová skratka na diktovanie v iných aplikáciách vyžadujú ďalšie komponenty: lokálny model/server, backend, autentifikáciu alebo natívny desktop/Android klient.
- Nedávaj API kľúče priamo do HTML/JavaScriptu. AI pripojenie musí ísť cez zabezpečený backend.
