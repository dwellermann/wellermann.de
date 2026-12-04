---
title: 'Vom Prompt zu Bauzeichnung (Teil 2): Software-Konzepte für die Entwurfsphase'
description: 'Warum herkömmliche KI-Chatbots beim Entwerfen scheitern – und wie wir Konzepte aus der modernen Programmierung sauber in die Bauzeichnung übertragen haben.'
pubDate: 2026-11-25
image: "/blogs/bim-konzept-hero.png"
tags: ['BIM', 'Open Source', 'KI', 'MCP', 'Architektur', 'Workflow']
author: "Daniel Wellermann"
---

## Kurzfassung

In Teil 1 stand das erste Einfamilienhaus zwar als 3D-Modell in **BIMCraft**, aber der Weg dorthin hatte im Alltag noch zu viel Reibung. Das verwendete Desktop-Setup war beim Modellwechsel zu starr, kannte neue Modelle oft zu spät und bremste den kreativen Fluss aus.

Auf der Suche nach einer besseren Lösung habe ich zunächst ein anderes Open-Source-CAD-System getestet, das auf dem Papier extrem stark aussieht – und bin dann auf einen ganz anderen Gedanken gekommen: **Statt auf das perfekte „Bau-KI-Tool“ zu warten, haben wir Konzepte aus der modernen Softwareentwicklung direkt in die Bauzeichnung und Entwurfsphase gebracht.** Das Ergebnis war der eigentliche Durchbruch.

## Problemstellung

Für echte Projekte – und erst recht, wenn man so ein Werkzeug irgendwann Architekten und Bauzeichnern an die Hand geben möchte – reichte ein einfacher Chat nicht mehr aus. Drei Dinge mussten sitzen:

- **Keine starre Modell-Bindung:** Schneller Zugriff auf aktuelle Modelle, ohne jedes Mal auf Software-Updates zu warten.
- **Disziplin vor dem ersten Strich:** Die KI darf nicht blind drauf loszeichnen, sondern muss wie ein guter Planer zuerst gezielte Rückfragen stellen.
- **Flüssiger Workflow:** Keine ständigen Bestätigungs-Klicks mitten im Ablauf und ein sauberer Fokus auf Bau-Logik statt auf technischen Ballast.

## Warum „einfach ein anderes System“ nicht die Lösung war

Zuerst lag der Gedanke nahe, einfach die CAD-Basis zu wechseln. Ein **anderes Open-Source-CAD-System**, das auf dem Papier extrem stark aufgestellt ist (moderne Datenbank-Basis, integrierte Vorschau-Mechanik, starker Datenfokus), machte im ersten Moment einen riesigen Eindruck.

![Praxistest eines alternativen Open-Source-CAD-Systems mit unsauberen Wandanschlüssen](/blog/cad-alternative-test.png)

Der echte Praxistest am Einfamilienhaus brachte dann aber die Ernüchterung:
- Im Alltag störten ständige Freigabe-Schleifen selbst bei angepassten Einstellungen.
- Vor allem aber passte das Ergebnis im Modell nicht: Wände und Raumanschlüsse saßen über die KI-Steuerung längst nicht so sauber wie in **BIMCraft**.

Auch ein Blick auf klassische Dokumenten-Plattformen oder reine Text-Modelle ohne visuelles Verständnis half nicht weiter. Das Problem lag nicht allein am CAD – **es lag an der Arbeitsweise dahinter.**

## Der Durchbruch: Moderne Programmier-Konzepte im Bau-Entwurf

In der Softwareentwicklung arbeitet man mit KI längst nicht mehr über einfache Frage-Antwort-Chats. Dort nutzt man strukturierte Agenten, klare Rollen und harte Prüfregeln. Genau diese Mechanismen haben wir auf **BIMCraft** und den Bau-Entwurf übertragen:

1. **Das Entwurfs-Gate (Erst fragen, dann zeichnen):**
   Genauso wie ein sauberer Entwicklungs-Agent zuerst Anforderungen klärt, bevor eine Zeile Code entsteht, ist unser Bau-Workflow jetzt hart verriegelt. Bei jedem neuen Gebäude muss die KI zuerst den aktuellen Projektstand prüfen, **3 bis 5 gezielte Fach-Rückfragen** (zu Raumgrößen, Treppenform, Fensterproportionen oder Ausrichtung) über ein strukturiertes Auswahlmenü stellen und einen Plan vorlegen. Erst nach bewusster Freigabe wird gezeichnet.
2. **Strikte Rollen-Trennung ohne Funktionsverlust:**
   Statt eines überladenen Alleskönners arbeitet der Entwurfs-Assistent in einer fokussierten Rolle – alles, was ablenkt, bleibt abgeschaltet. Gleichzeitig lassen sich verschiedene Aufgabenbereiche sauber nach Projektkontext trennen, sodass Entwicklung und Bauplanung sich gegenseitig nicht stören.
3. **Live-Regelwerk & Zero-Friction:**
   Änderungen an unseren Bau-Leitlinien greifen sofort im laufenden Betrieb ohne Neustart. Und statt vor jeder einzelnen Wand um Erlaubnis zu fragen, laufen geprüfte Modell-Befehle sauber gebündelt durch – während hängende Schnittstellen direkt aus der Oberfläche heraus neu initialisiert werden können.

![Strukturiertes Rückfrage-Menü in der Entwurfsphase vor dem ersten Zeichenbefehl](/blog/entwurf-rueckfragen.png)

![Ergebnis der strukturierten Umsetzung im Zusammenspiel mit BIMCraft](/blog/bimcraft-ergebnis-workflow.png)

## Was das für ein Team bedeutet

Bei diesem Schritt ist mir noch etwas Grundlegendes klar geworden:

- **Klare Regeln schlagen verstecktes „Chat-Memory“:** Im Büro ist ein unsichtbares KI-Gedächtnis pro Arbeitsplatz eher gefährlich, weil am Ende jeder Kollege andere Ergebnisse bekommt. Transparente, gemeinsam gepflegte Regeln und Checklisten sorgen dafür, dass alle nach demselben Büro-Standard arbeiten.
- **Eigenes Branding ist der nächste logische Schritt:** Durch den offenen Unterbau lässt sich so eine Umgebung bei Bedarf sogar komplett ins eigene **Firmen-Branding** gießen – vom Logo bis zur maßgeschneiderten Oberfläche. So gibt man Architekten und Bauzeichnern kein fremdes Entwickler-Werkzeug in die Hand, sondern ein eigenes, vertrautes Arbeitsmittel.

## Mein Fazit

**Erst durch die Übertragung moderner Software-Konzepte ist aus dem Experiment ein echtes Bau-Werkzeug geworden.**

Auf dem Papier klingen viele neue KI- und CAD-Systeme beeindruckend – aber in der Praxis entscheidet das Zusammenspiel aus sauberer Geometrie und einem disziplinierten Entwurfs-Prozess. Mit diesem Fundament steht der Unterbau jetzt bombenfest.

Als Nächstes wartet damit endlich der Schritt in die echte Praxis: **wiederverwendbare Bauteil-Familien**, **eigene Rechen-Schnittstellen im Hintergrund** – und die spannende Frage, wie sauber wir die **DIN 276** direkt an das Modell bekommen.


Angepasste Screenshot-Tipps (ohne das Geheimnis zu verraten!)

Damit auf den Bildern weder OpenCode noch OCD im Namen sichtbar werden, empfiehlt sich ein kleiner Zuschnitt (Crop) oder kurzes Verpixeln der Titelleiste:

    /blogs/bim-konzept-hero.png (Titelbild):

        Motiv: Rechts das fertige 3D-Haus in BIMCraft, links ein zugeschnittener Ausschnitt deines Agenten-Chats im Bau-Modus (ohne Fenstertitel/App-Logo oben, sodass man nur die clevere Interaktion sieht).

    /blog/cad-alternative-test.png (Der anonyme Vergleich):

        Motiv: Ausschnitt aus der 3D-/Grundriss-Ansicht mit den verschobenen Wänden – oben den Programmnamen abschneiden/unkenntlich machen, sodass man nur die fehlerhafte Geometrie + Vorschau-Banner erkennt.

    /blog/entwurf-rueckfragen.png (Das „Entwurfs-Gate“):

        Motiv: Ein enger Screenshot nur von dem Auswahl-Widget mit den 3–5 Bau-Rückfragen (Treppenform, Fenstergrößen, Raummaße). Das sieht extrem professionell aus und verrät trotzdem nicht, welches Programm dahintersteckt.

    /blog/bimcraft-ergebnis-workflow.png (Saubere Ausführung):

        Motiv: Ein Ausschnitt der laufenden Bau-Schritte (ausgeführte Wand-/Raum-Befehle) neben dem Ergebnis in BIMCraft – wieder eng zugeschnitten auf den Ablauf statt auf die Menü-Leiste.
