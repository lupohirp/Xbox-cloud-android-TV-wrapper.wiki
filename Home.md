# Xbox Cloud TV — Wrapper Android TV

Wrapper nativo **Android TV / Google TV** (minimo **Android TV 12 / API 31**) basato su Chromium WebView per **Xbox Cloud Gaming** (`https://play.xbox.com`), progettato per offrire un'esperienza fluida su Smart TV 1080p e 4K con menu impostazioni integrato stile **Better xCloud**.

## Funzionalità principali

* **Android TV 12+ (`minSdk = 31`, `targetSdk = 35`)**: tema scuro fullscreen `#101010`, orientamento `landscape`, supporto `LEANBACK_LAUNCHER` (banner TV `320×180dp`) e `LAUNCHER` standard, `FLAG_KEEP_SCREEN_ON` e barra di sistema nascosta con `WindowInsetsControllerCompat`.
* **Pannello Impostazioni Stream stile Better xCloud**: accessibile in qualsiasi momento (**Indietro lungo ~0.5s**, tasto **MENU/INFO/BLU** o pulsante **`⚙️ Impostazioni`** nei menu) e navigabile con telecomando o controller per testare dal vivo Player (`Video`, `WebGL2 Compatibile TV`, `WebGL2 Desync`), Nitidezza (`0–10`), FPS (`60`/`45`/`30`), Contrasto/Saturazione/Luminosità, Risoluzione, Codec H.264, Bitrate e Barra Statistiche WebRTC.
* **Scaling dinamico Menu vs. In-Game (1:2 esatto su 4K)**: menu grandi e leggibili a `1280×720` nella libreria giochi, con viewport di gioco a `1920×1080` (scala intera 1:2 su pannelli 4K) attivo **solo sullo stream WebRTC reale**.
* **UI Menu accelerata per Smart TV**: rimuove `backdrop-filter`, sfondi animati (`BackgroundImageAbsoluteContainer`), animazioni delle card e telemetria di rete (`204` in `shouldInterceptRequest`), mantenendo reattiva la navigazione con D-pad e pad.
* **Supporto nativo Gamepad API**: focus persistente sulla WebView, protezione dal tasto **B** del controller e nessun reload al collegamento/scollegamento del pad Bluetooth.
* **APK Release firmato in modo persistente**: build automatica su GitHub Actions con firma fissa e `versionCode` crescente, così gli aggiornamenti futuri si installano sopra la versione precedente mantenendo login e cookie Xbox.

## Indice della Wiki

1. [[Installazione e Aggiornamenti|Installazione-e-Aggiornamenti]] — Sideload su Android TV / Google TV, permessi, login Microsoft e gestione aggiornamenti.
2. [[Controlli e Impostazioni Stream|Controlli-e-Nitidezza]] — Uso del controller Xbox, del telecomando TV e tutte le 11 opzioni del pannello stile Better xCloud.
3. [[Risoluzione e Ottimizzazione TV|Risoluzione-e-Ottimizzazione-TV]] — Differenza tra `Video`, `WebGL2 Compatibile TV` (anti-schermata bianca su Bravia) e `WebGL2 Desync`, stats live e consigli per **Sony Bravia 3**.
4. [[Build e Firma APK|Build-e-Firma-APK]] — Architettura tecnica, GitHub Actions, GitHub Secrets e compilazione locale.
