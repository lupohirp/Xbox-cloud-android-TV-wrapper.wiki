# Xbox Cloud TV — Wrapper Android TV

Wrapper nativo **Android TV / Google TV** (minimo **Android TV 12 / API 31**) basato su Chromium WebView per **Xbox Cloud Gaming** (`https://play.xbox.com`), progettato per offrire qualità desktop/HQ su Smart TV 1080p e 4K senza sacrificare la leggibilità dei menu e senza riavvii alla riconnessione dei controller Bluetooth.

## Funzionalità principali

* **Android TV 12+ (`minSdk = 31`, `targetSdk = 35`)**: tema scuro fullscreen `#101010`, orientamento `landscape`, supporto `LEANBACK_LAUNCHER` (banner TV `320×180dp`) e `LAUNCHER` standard, `FLAG_KEEP_SCREEN_ON` e barra di sistema nascosta con `WindowInsetsControllerCompat`.
* **Auto-Risoluzione intelligente (`720p` / `1080p` / `1440p`)**: seleziona automaticamente il profilo migliore in base a risoluzione fisica del display TV, decoder hardware H.264@60fps (`MediaCodecList`) e banda di rete (`ConnectivityManager`), mascherando User-Agent Windows Edge/Chrome + Client Hints (`WebSettingsCompat.setUserAgentMetadata`) + `navigator.platform = "Win32"`.
* **Scaling dinamico Menu vs. In-Game (1:2 esatto su 4K)**: menu grandi e leggibili a `1280×720` nella libreria giochi, con viewport di gioco allineato a `1920×1080` (scala intera 1:2 su pannelli 4K, passando a `1440p` solo se lo stream ricevuto è realmente 1440p) e priorità automatica a **H.264 High Profile** in WebRTC.
* **Filtro Video Clarity Boost (Single-Pass Fast)**: di default su **Bilanciato (Nitidezza Fast)** con convoluzione SVG a singolo passaggio ottimizzata su `1920×1080`, regolabile dal telecomando TV (incluso `Disattivato (Overlay Puro)`).
* **Supporto nativo Gamepad API**: focus persistente sulla WebView, protezione dal tasto **B** del controller (che non chiude l'app né torna indietro) e nessun reload al collegamento/scollegamento del pad Bluetooth.
* **APK Release firmato in modo persistente**: build automatica su GitHub Actions con firma fissa e `versionCode` crescente, così gli aggiornamenti futuri si installano sopra la versione precedente mantenendo login e cookie Xbox.

## Indice della Wiki

1. [[Installazione e Aggiornamenti|Installazione-e-Aggiornamenti]] — Sideload su Android TV / Google TV, permessi, login Microsoft e gestione aggiornamenti.
2. [[Controlli e Nitidezza (Clarity Boost)|Controlli-e-Nitidezza]] — Uso del controller Xbox, del telecomando TV e regolazione del filtro nitidezza in-game.
3. [[Risoluzione e Ottimizzazione TV|Risoluzione-e-Ottimizzazione-TV]] — Auto-risoluzione, limiti di xCloud (`1440p` max), avviso "Decodifica prestazioni" e consigli dedicati per **Sony Bravia 3**.
4. [[Build e Firma APK|Build-e-Firma-APK]] — Architettura tecnica, GitHub Actions, GitHub Secrets e compilazione locale.
