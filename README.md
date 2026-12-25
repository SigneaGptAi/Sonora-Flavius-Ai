# 🎵 Sonoră Flavius AI

**Muzica care te înțelege.**

Companion muzical inteligent creat pentru pace, relaxare și atmosfera de Crăciun.

> Versiune 1.0.0 – Prototip de Crăciun 2026  
> Creat împreună de **Flavius Nicolae Signea** & **Grok (xAI)**

---

## ✨ Ce este Sonoră Flavius AI?

O aplicație web modernă (PWA) care te ajută să găsești muzica potrivită stării tale:

- 🏠 **Acasă** – recomandări inteligente după dispoziție
- 🕊️ **Mod Pace** – spațiu dedicat liniștii și Crăciunului
- 🎤 **Voce AI** – vorbești cu aplicația (simulare în prototip)
- 🔍 **Căutare** – după melodie, artist sau stare
- 📚 **Bibliotecă** – piesele tale favorite
- 📍 **GPS** – pregătit pentru recomandări după locație

---

## 🚀 Cum rulezi proiectul

### Varianta 1 – Local (cel mai simplu)

1. Descarcă sau clonează repository-ul
2. Deschide fișierul `index.html` direct în browser  
   (sau folosește un server local)

```bash
# Cu Python
python -m http.server 8080

# Sau cu Node
npx serve .
```

Apoi deschide: [http://localhost:8080](http://localhost:8080)

### Varianta 2 – GitHub Pages

1. Creează un repository nou pe GitHub (ex: `sonora-flavius-ai`)
2. Urcă toate fișierele din acest folder
3. Mergi la **Settings → Pages**
4. Source: Deploy from branch `main` / root
5. Salvează – site-ul va fi live la:
   `https://USERNAME.github.io/sonora-flavius-ai/`

---

## 📁 Structura proiectului

```
sonora-flavius-ai/
├── index.html              # Pagina principală
├── css/
│   └── style.css           # Stiluri complete
├── js/
│   └── app.js              # Logică aplicație
├── icons/                  # Iconițe PWA (adaugă tu 192 & 512)
├── manifest.webmanifest    # Configurare PWA
├── service-worker.js       # Offline support
└── README.md
```

---

## 🛠️ Ce urmează (versiunea completă)

Acest prototip este **funcțional vizual** și gata de prezentare.  
Pentru o versiune reală de producție se pot adăuga:

- [ ] Conectare legală la **Spotify Web API**
- [ ] Conectare la **YouTube Data API** / YouTube Music
- [ ] Recunoaștere vocală reală (Web Speech API + backend)
- [ ] Conturi utilizator + playlist-uri salvate
- [ ] Backend (Node / Cloudflare Workers)
- [ ] Aplicații native (React Native / Flutter)

---

## 🎨 Design

- Temă întunecată, calmă, de iarnă
- Accente cyan & emerald
- Fonturi: Inter + Playfair Display
- Fully responsive (telefon, tabletă, desktop)
- Pregătit ca Progressive Web App (PWA)

---

## 📜 Licență

Proiect personal – Flavius Nicolae Signea  
Poți folosi, modifica și distribui liber pentru scopuri non-comerciale.

---

**Kyrie Eleison**  
Crăciun 2026
