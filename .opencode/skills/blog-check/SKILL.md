---
name: blog-check
description: Prüft Blogposts auf wellermann.de vor Veröffentlichung oder LinkedIn-Rollout auf Wording, Bilder, Frontmatter und Arbeitsnotizen.
---

# Blog-Check (`wellermann.de`)

Prüfe den angegebenen Blogpost in `src/content/blog/` systematisch auf folgende Punkte und berichte kurz mit konkreten Zeilenangaben:

1. **Perspektive & Ton:**
   - Durchgängig „Ich“-Perspektive für private Eigenprojekte (kein versehentliches „Wir“ / „Unser“).
   - Bodenständiger Macher-Ton („Hier ist Real!“), kein KI-Bullshit-Bingo.
2. **Sauberkeit & Compliance:**
   - Keine liegen gebliebenen Arbeitsnotizen, Prompt-Reste oder Screenshot-Regieanweisungen.
   - Keine internen Arbeitgeber-Informationen (PLANSITE / Brüninghoff) oder Firmen-Interna.
3. **Bilder & Pfade:**
   - Prüfe `image:` im Frontmatter sowie alle Markdown-Bilder (`![...](...)`) darauf, ob die Dateien wirklich in `public/` existieren (Achtung: `/blog/...`, nicht `/blogs/...`).
4. **Frontmatter:**
   - `title`, `description` (knackig für Vorschaukarten), `pubDate`, `image`, `tags`, `author` vollständig.
