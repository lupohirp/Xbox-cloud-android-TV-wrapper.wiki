# Risoluzione e Ottimizzazione TV

## Limiti reali di Xbox Cloud Gaming

* **Massimo server-side:** Xbox Cloud Gaming (`play.xbox.com`) eroga uno stream fino a **1440p (`2560×1440`, fino a ~30 Mbps)** solo con abbonamento **Xbox Game Pass Ultimate** e sui titoli/regioni abilitati.
* I piani inferiori o con supporto pubblicitario sono limitati lato server a **1080p**. **Il 4K nativo in streaming non è supportato da Microsoft.**

---

## Come funziona l'Auto-Risoluzione nell'app

All'avvio l'app analizza automaticamente dispositivo e connessione:

1. **Risoluzione fisica del pannello TV:** legge `display.mode.physicalWidth × physicalHeight` (es. `3840×2160` su TV 4K o `1920×1080` su Full HD).
2. **Decoder Hardware H.264 @ 60fps:** interroga `MediaCodecList` cercando un decoder hardware accelerato (`video/avc`) che supporti `areSizeAndRateSupported(width, height, 60.0)`.
3. **Banda stimata di rete:** verifica tramite `ConnectivityManager` la capacità stimata in download (`linkDownstreamBandwidthKbps`) e l'eventuale collegamento Ethernet.

In base ai risultati seleziona il profilo target inviato a xCloud tramite spoofing Desktop Windows (User-Agent Edge/Chrome + `WebSettingsCompat.setUserAgentMetadata` con `platform="Windows"` + `navigator.platform="Win32"`):

* **1440p (`2560×1440`)**: pannello > 1080p + decoder HW `1440p@60` + banda stimata `>= 30 Mbps` (o Ethernet con banda non stimata).
* **1080p (`1920×1080`)**: pannello >= 1080p + decoder HW `1080p@60` + banda `>= 15 Mbps` (o non stimata).
* **720p (`1280×720`)**: fallback di sicurezza se hardware o banda non soddisfano le soglie.

All'avvio della partita, un Toast mostra la risoluzione reale ricevuta dal server rispetto al profilo scelto (es. `Stream: 1920x1080 (Auto: 1440p)`).

---

## Modalità Menu vs. Modalità In-Game (e H.264 High Profile)

* **Nei Menu:** il viewport viene impostato a `1280px` scalato allo schermo TV, così card, copertine e testi risultano grandi e leggibili dal divano anche su TV 4K.
* **In-Game:** l'app imposta la priorità WebRTC su **H.264 High Profile** (`profile-level-id=64...`, poi Main `4d...`) per avere una compressione molto più pulita a 60 fps, e mantiene il viewport a `1920×1080` (scaling intero esatto `1:2` su TV 4K, passando a `2560×1440` solo se lo stream ricevuto è effettivamente `1440p`). Il tutto si attiva **solo sul flusso WebRTC reale** (`video.srcObject != null` o percorso `/launch/`), ignorando trailer e video pubblicitari.

---

## Avviso "Decodifica prestazioni"

Se in alto compare il banner nativo di xCloud *"Decodifica prestazioni"* (*Decode performance*), non indica un problema di linea Internet ma un tempo di decodifica del singolo frame superiore a ~16 ms da parte della TV. Può apparire brevemente nella transizione tra lo spot pre-roll e l'avvio del gioco; se persiste in partita, significa che il SoC della TV è vicino al limite nel decodificare in tempo reale H.264 a 60 fps.

---

## Consigli specifici per Sony Bravia 3 (Google TV 4K)

* **Modalità Immagine:** imposta **Gioco** dalle Impostazioni Rapide Sony per ridurre l'input lag al minimo.
* **Reality Creation:** imposta su **Manuale** (valore `15–30`) dal menu TV in abbinamento a **Bilanciato (Nitidezza Fast)** (oppure **Disattivato (Overlay Puro)** se vuoi delegare tutto al processore Sony senza alcun filtro WebView).
* **Regolazione filtro dal telecomando Bravia:** poiché Google TV intercetta il tasto Impostazioni Rapide a livello di sistema, il modo più immediato per cambiare preset (`Disattivato (Overlay Puro)` / `Bilanciato (Nitidezza Fast)` / `Nitidezza Media (Single-Pass)` / `Contrasto+ (No SVG)`) in gioco è **tenere premuto il tasto Indietro del telecomando TV per ~0.5 secondi**.
