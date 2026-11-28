# Risoluzione e Ottimizzazione TV

## Limiti di xCloud e Profilo 1080p

* I piani base / standard di Xbox Cloud Gaming trasmettono fino a **1080p (`1920×1080`)**; il tetto dell'app è calibrato su **1080p / 720p** in modo da garantire lo scaling intero esatto (`1:2`) su pannelli 4K senza sovraccaricare inutilmente la GPU.

---

## Sblocco 1080p-HQ (`tizen`) + Patch SDP WebRTC (20 Mbps)

All'avvio l'app verifica pannello TV (`display.mode`), decoder hardware `video/avc` a 60 fps (`MediaCodecList`) e banda stimata (`ConnectivityManager`, soglia `15 Mbps` per `1080p`), mascherando la WebView come Windows Edge/Chrome (`UserAgentMetadata` + `navigator.platform = "Win32"`).

Inoltre, seguendo l'approccio di **Better xCloud**:

1. **Intercettazione `fetch` (`/sessions/cloud/play`):** invia `x-ms-device-info` con `osName: "tizen"` e `dimensions: 4096×2160` per richiedere ai server Microsoft il profilo **1080p-HQ** ad alto bitrate anziché il profilo web/Android standard.
2. **Patch SDP WebRTC (`setLocalDescription` / `setRemoteDescription`):** dà priorità a **H.264 High/Main Profile** (`64...` / `4d...`) rispetto al Baseline (`42...`) e alza i limiti di banda fino a **20 Mbps** (`b=AS:20000` e `x-google-min/start/max-bitrate`).

---

## Modalità Menu vs. Modalità In-Game

* **Nei Menu (UI accelerata):**
  * Il viewport viene impostato a `1280px` scalato allo schermo TV per avere testi e copertine leggibili dal divano.
  * Un CSS dedicato disabilita i `backdrop-filter` (sfocature GPU costose), nasconde gli sfondi dinamici fullscreen (`BackgroundImageAbsoluteContainer`) e le animazioni delle card/frecce/dropdown, e mette in pausa eventuali video promo/trailer in background.
  * Nessun `MutationObserver` sul `<body>`: l'observer controlla solo `<head>`, i log console (`log`/`info`/`debug`) vengono silenziati e le chiamate a host di telemetria (`browser.events.data.microsoft.com`, `vortex.data.microsoft.com`, `clarity.ms`, ecc.) vengono bloccate nativamente in `shouldInterceptRequest` (`204 No Content`).
* **In-Game:** il viewport passa a `1920×1080` (solo sullo stream WebRTC reale `video.srcObject != null` o `/launch/`, ignorando spot e trailer) e attiva il renderer **WebGL2 AMD FidelityFX CAS** (`desynchronized: true`, `antialias: false`, video `1×1px`).

---

## Avviso "Decodifica prestazioni"

Se in alto compare il banner nativo di xCloud *"Decodifica prestazioni"* (*Decode performance*), non indica un problema di linea Internet ma un tempo di decodifica del singolo frame superiore a ~16 ms da parte della TV.

---

## Consigli specifici per Sony Bravia 3 (Google TV 4K)

* **Modalità Immagine:** imposta **Gioco** dalle Impostazioni Rapide Sony per ridurre l'input lag al minimo.
* **Reality Creation:** imposta su **Manuale** (`15–30`) dal menu TV in abbinamento a **WebGL2 CAS 60fps** (oppure `45fps` / `30fps` / `Nativo 60fps (1080p-HQ Puro)`).
* **Regolazione dal telecomando Bravia:** **tieni premuto Indietro per ~0.5 secondi** per ciclare in partita tra `WebGL2 CAS 60fps (Better xCloud)`, `WebGL2 CAS 45fps (Bilanciato)`, `WebGL2 CAS 30fps (Fluido)` e `Nativo 60fps (1080p-HQ Puro)`.
