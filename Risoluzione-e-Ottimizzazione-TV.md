# Risoluzione e Ottimizzazione TV

## Limiti di xCloud e Profilo 1080p

* I piani base / standard di Xbox Cloud Gaming trasmettono fino a **1080p (`1920×1080`)**; il tetto dell'app è calibrato su **1080p / 720p** in modo da garantire lo scaling intero esatto (`1:2`) su pannelli 4K senza sovraccaricare inutilmente la GPU.

---

## Patch SDP WebRTC (High Profile + 20 Mbps) e Auto-Risoluzione

All'avvio l'app verifica pannello TV (`display.mode`), decoder hardware `video/avc` a 60 fps (`MediaCodecList`) e banda stimata (`ConnectivityManager`, soglia `15 Mbps` per `1080p`), mascherando la WebView come Windows Edge/Chrome (`UserAgentMetadata` + `navigator.platform = "Win32"`).

In aggiunta, l'app intercetta `RTCPeerConnection.setLocalDescription` / `setRemoteDescription` e `setCodecPreferences` per:

1. Dare priorità assoluta a **H.264 High Profile (`profile-level-id=64...`)** e poi Main (`4d...`) rispetto al profilo Baseline (`42...`).
2. Alzare i parametri di bitrate negoziati fino a **20 Mbps** (`b=AS:20000` e `x-google-min/start/max-bitrate`), riducendo l'effetto "pastoso" della compressione prima ancora del rendering.

---

## Modalità Menu vs. Modalità In-Game

* **Nei Menu:** il viewport viene impostato a `1280px` scalato allo schermo TV, così card, copertine e testi risultano grandi e leggibili dal divano anche su TV 4K.
* **In-Game:** il viewport passa a `1920×1080` (solo sullo stream WebRTC reale `video.srcObject != null` o `/launch/`, ignorando spot e trailer) e attiva il renderer **WebGL Nitido** (default `30fps` per bilanciare nitidezza e fluidità).

---

## Avviso "Decodifica prestazioni"

Se in alto compare il banner nativo di xCloud *"Decodifica prestazioni"* (*Decode performance*), non indica un problema di linea Internet ma un tempo di decodifica del singolo frame superiore a ~16 ms da parte della TV.

---

## Consigli specifici per Sony Bravia 3 (Google TV 4K)

* **Modalità Immagine:** imposta **Gioco** dalle Impostazioni Rapide Sony per ridurre l'input lag al minimo.
* **Reality Creation:** imposta su **Manuale** (`15–30`) dal menu TV in abbinamento a **WebGL Nitido 30fps (Via di mezzo)** oppure a **Nativo 60fps (Senza Filtro)** se preferisci i 60 fps puri con il solo upscaling hardware Sony + patch SDP 20 Mbps.
* **Regolazione dal telecomando Bravia:** **tieni premuto Indietro per ~0.5 secondi** per ciclare in partita tra `WebGL Nitido 30fps (Via di mezzo)`, `WebGL Nitido 45fps (Bilanciato)`, `WebGL Nitido 60fps (Max)` e `Nativo 60fps (Senza Filtro)`.
