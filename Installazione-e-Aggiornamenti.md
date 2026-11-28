# Installazione e Aggiornamenti

## Requisiti minimi

* **Sistema operativo:** Android TV 12 o superiore (`minSdk = 31`) / Google TV.
* **WebView di sistema:** Android System WebView aggiornata (consigliato tramite Google Play Store sulla TV).
* **Connessione:** Wi-Fi 5 GHz o cavo Ethernet (consigliato almeno `15 Mbps` stabili per `1080p`, `30+ Mbps` per `1440p`).

---

## Installazione sulla TV

1. Scarica l'ultimo APK firmato dalla sezione Releases:
   * **Link diretto:** `https://github.com/lupohirp/Xbox-cloud-android-TV-wrapper/releases/download/latest/xbox-tv-webview.apk`
2. Puoi installarlo in due modi:
   * **App "Downloader" su Android TV / Google TV:** inserisci il link diretto qui sopra, scarica e conferma l'installazione (abilitando *"Origini sconosciute"* per Downloader nelle impostazioni sicurezza della TV).
   * **Via `adb` da PC:**
     ```bash
     adb connect <IP_DELLA_TV>:5555
     adb install xbox-tv-webview.apk
     ```

---

## Aggiornamenti (Firma persistente)

A partire dalla **build CI #6** (commit `685b66b`), l'APK viene firmato con un **keystore di release permanente** salvato nei GitHub Secrets e con `versionCode` incrementale automatico.

* **Se avevi installato una build precedente alla #6** (firmata con chiave debug temporanea): disinstalla la vecchia versione **una sola volta** prima di installare la nuova release.
* **Da questa versione in poi:** ogni nuovo aggiornamento potrà essere installato **direttamente sopra l'app esistente** senza disinstallare, conservando sessione Microsoft, cookie e preferenza di nitidezza.

---

## Login Microsoft e Permessi

* **Autenticazione OAuth:** tutto il flusso di accesso (`login.live.com`, `login.microsoftonline.com`) rimane integrato dentro la WebView; cookie e cookie di terze parti vengono salvati su disco (`CookieManager.flush()` in `onPause` e `onStop`).
* **Permessi WebRTC / DRM:** alla prima richiesta la WebView concede automaticamente `RESOURCE_PROTECTED_MEDIA_ID` (DRM) e richiede il permesso Android `RECORD_AUDIO` se un gioco/chat richiede il microfono.
