# Soundtube
# 🎵 Soundtube

Un player audio YouTube minimalist și prietenos pentru copii, optimizat pentru navigare simplă, descoperire rapidă de povești și cântece, fără reclame invazive sau interfețe aglomerate.

![Soundtube Logo](logo.png)

## 🚀 Caracteristici principale

- **Căutare live YouTube:** Găsește instantaneu cântece, povești, desene sau muzică relaxantă.
- **Redare optimizată:** Mod audio/video cu dock de control compact (Play, Pauză, Înainte, Înapoi).
- **Lista de Favorite:** Salvează clipurile preferate direct în browser (local în telefon/laptop).
- **Control parental (PIN):** Secțiune securizată cu cod PIN (`1234`) pentru configurarea cheii API.
- **Siguranță & Intimitate:** Nu colectează date personale și rulează integral pe serverul tău static.

---

## 🛠️ Configurare rapidă pe GitHub Pages

Pentru a rula aplicația direct pe telefon sau laptop fără erori de redare (eliminând *Error 153* din fișierele locale `file://`):

### 1. Adăugarea fișierelor pe GitHub
1. Creează un repository public pe GitHub numit `soundtube`.
2. Încarcă fișierul aplicației redenumit ca `index.html`.
3. Încarcă imaginea de logo redenumită ca `logo.png` în același folder.
4. Adaugă acest fișier `README.md`.

### 2. Activarea GitHub Pages
1. În repository, mergi la **Settings** -> **Pages** (meniul din stânga).
2. La secțiunea **Build and deployment -> Branch**, selectează `main` și `/ (root)`.
3. Apasă **Save**.
4. În 1-2 minute, aplicația ta va fi live la adresa:  
   `https://<nume-utilizator>.github.io/soundtube/`

---

## 🔑 Obținerea și configurarea cheii API (YouTube Data API v3)

Pentru a activa funcția de căutare:

1. Intră în **[Google Cloud Console](https://console.cloud.google.com/)**.
2. Creează un proiect nou (de exemplu, `soundtube-kids`).
3. Mergi la **APIs & Services -> Library**, caută **YouTube Data API v3** și apasă **Enable**.
4. Mergi la **APIs & Services -> Credentials**:
   - Apasă **+ Create credentials** -> **API key**.
   - Copiază cheia generată (`AIza...`).
5. Deschide aplicația ta pe GitHub Pages, apasă pe **Settings** (PIN `1234`), lipește cheia în câmpul dedicat și apasă **Salvează**.

---

## 📱 Adăugare pe ecranul principal (telefon)
Pe telefonul tău, deschide URL-ul aplicației în browser (Chrome / Safari / Brave), deschide meniul browserului și alege **Add to Home screen** (Adaugă pe ecranul de pornire) pentru a o folosi ca pe o aplicație nativă!
