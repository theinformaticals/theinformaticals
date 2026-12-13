# the informaticals: Coming-soon-Website

Startseite für **theinformaticals.com**, gebaut mit [Astro](https://astro.build).
Astro erzeugt schnelle, statische Seiten und lässt sich später leicht erweitern,
zum Beispiel mit einer Seite pro Video samt Artikel und Quellen.

## Was drin ist

```
src/
  pages/index.astro          die Seite (Texte, Links, Meta-Daten)
  components/Logo.astro      Pixel-Logo, der orange Punkt springt
  components/Wordmark.astro  "the informaticals" mit orangem i-Punkt
  components/Background.astro  Punktraster + Linie, die sich zeichnet
  styles/global.css          Farben und Grundstil
public/
  favicon.svg, favicon-32.png, apple-touch-icon.png
  og.png                     Vorschaubild für Links (1200x630)
```

Die Schrift Inter wird mitgeliefert (über `@fontsource/inter`) und nicht von
Google geladen.

## Texte oder Links ändern

Alles steht oben in `src/pages/index.astro`: Beschreibung, TikTok- und
YouTube-Link. Farben stehen in `src/styles/global.css`.

## Lokal ansehen (optional)

Du brauchst Node.js (schon installiert, wenn du Claude Code nutzt):

```bash
npm install
npm run dev
```

Dann im Browser http://localhost:4321 öffnen.

## 1. Auf GitHub hochladen

1. Auf https://github.com einloggen, oben rechts **+ → New repository**.
2. Name: `theinformaticals`, auf **Private** oder **Public** stellen, **Create repository**.
3. Auf der leeren Seite auf **uploading an existing file** klicken.
4. Den **Inhalt** dieses Ordners hineinziehen (die Dateien und Ordner, nicht den Ordner selbst).
5. Unten **Commit changes** klicken.

Tipp: Wenn die Datei `.gitignore` beim Hochladen fehlt, ist das kein Problem.
Mit Git im Terminal geht es auch:

```bash
git init
git add .
git commit -m "Coming soon page"
git branch -M main
git remote add origin https://github.com/DEINNAME/theinformaticals.git
git push -u origin main
```

## 2. Mit Vercel verbinden

1. Auf https://vercel.com mit **Continue with GitHub** anmelden.
2. **Add New… → Project**, dann beim Repository `theinformaticals` auf **Import**.
3. Vercel erkennt Astro automatisch. Einfach **Deploy** klicken.
4. Nach etwa einer Minute ist die Seite unter einer Adresse wie
   `theinformaticals.vercel.app` online.

Jede Änderung, die du später auf GitHub hochlädst, geht automatisch live.

## 3. Domain theinformaticals.com verbinden

1. In Vercel im Projekt: **Settings → Domains**.
2. `theinformaticals.com` eintragen und **Add** klicken. Vercel fragt, ob auch
   `www.theinformaticals.com` dazu soll: ja.
3. **Domain bei Vercel gekauft?** Dann ist nichts weiter zu tun.
4. **Domain woanders gekauft** (z. B. Cloudflare, Namecheap, IONOS)? Vercel zeigt
   dir an, welche DNS-Einträge du beim Anbieter setzen musst. Typischerweise:
   - Typ **A**, Name `@`, Wert: die IP-Adresse, die Vercel anzeigt
   - Typ **CNAME**, Name `www`, Wert: die Adresse, die Vercel anzeigt
   
   Nimm immer genau die Werte aus Vercel. Bei Cloudflare den Proxy
   (orange Wolke) für diese Einträge auf **DNS only** stellen.
5. Es kann ein paar Minuten bis Stunden dauern, bis die Domain funktioniert.
   Das HTTPS-Zertifikat erstellt Vercel automatisch.

## Bevor die Seite richtig losgeht

Wer in Deutschland eine Website betreibt, braucht oft ein **Impressum** und
eine **Datenschutzerklärung**, spätestens wenn der Kanal geschäftlich wird.
Das gehört in eine spätere Version der Seite. Kläre im Zweifel, was für dich
gilt (das hier ist keine Rechtsberatung).
