# Xbox Cloud TV — Wrapper Android TV

Wrapper nativo **Android TV / Google TV** (minimo **Android TV 12 / API 31**) basato su Chromium WebView per **Xbox Cloud Gaming** (`https://play.xbox.com`), progettato per offrire qualità desktop/HQ su Smart TV 1080p e 4K senza sacrificare la leggibilità dei menu e senza riavvii alla riconnessione dei controller Bluetooth.

## Funzionalità principali

* **Android TV 12+ (`minSdk = 31`, `targetSdk = 35`)**: tema scuro fullscreen `#101010`, orientamento `landscape`, supporto `LEANBACK_LAUNCHER` (banner TV `320×180dp`) e `LAUNCHER` standard, `FLAG_KEEP_SCREEN_ON` e barra di sistema nascosta con `WindowInsetsControllerCompat`.
* **Sblocco 1080p-HQ + Patch SDP**: intercetta `/sessions/cloud/play` in stile Better xCloud (`x-ms-device-info` + `osName: "tizen"`), applica User-Agent Desktop + Client Hints (`Windows`), priorità **H.264 High/Main Profile** e bitrate fino a **20 Mbps** (`b=AS:20000`).
* **Scaling dinamico Menu vs. In-Game (1:2 esatto su 4K)**: menu grandi e leggibili a `1280×720` nella libreria giochi, con viewport di gioco a `1920×1080` (scala intera 1:2 su pannelli 4K) attivo **solo sullo stream WebRTC reale**.
* **Renderer WebGL2 AMD FidelityFX CAS**: basato sul motore di Better xCloud (`desynchronized: true`, `antialias: false`, upload `gl.RGB` e trucco `1×1px` sul `<video>` Android TV), con pacing regolabile al volo dal telecomando (`60fps` / `45fps` / `30fps` / `Nativo 60fps`).
* **UI Menu accelerata per Smart TV**: rimuove `backdrop-filter`, sfondi animati (`BackgroundImageAbsoluteContainer`), animazioni delle card, trailer in background e telemetria di rete (`204` in `shouldInterceptRequest`), mantenendo reattiva la navigazione con D-pad e pad.
* **Supporto nativo Gamepad API**: focus persistente sulla WebView, protezione dal tasto **B** del controller (che non chiude l'app né torna indietro) e nessun reload al collegamento/scollegamento del pad Bluetooth.
* **APK Release firmato in modo persistente**: build automatica su GitHub Actions con firma fissa e `versionCode` crescente, così gli aggiornamenti futuri si installano sopra la versione precedente mantenendo login e cookie Xbox.

## Indice della Wiki

1. [[Installazione e Aggiornamenti|Installazione-e-Aggiornamenti]] — Sideload su Android TV / Google TV, permessi, login Microsoft e gestione aggiornamenti.
2. [[Controlli e Nitidezza (Clarity Boost)|Controlli-e-Nitidezza]] — Uso del controller Xbox, del telecomando TV e regolazione del filtro nitidezza in-game.
3. [[Risoluzione e Ottimizzazione TV|Risoluzione-e-Ottimizzazione-TV]] — Auto-risoluzione, limiti di xCloud (`1440p` max), avviso "Decodifica prestazioni" e consigli dedicati per **Sony Bravia 3**.
4. [[Build e Firma APK|Build-e-Firma-APK]] — Architettura tecnica, GitHub Actions, GitHub Secrets e compilazione locale.
