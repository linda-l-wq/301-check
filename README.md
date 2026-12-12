# 301 Redirect Check

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/linda-l-wq/301-redirect-check/blob/main/301_Redirect_Check.ipynb)

Ein einfaches Tool für **Google Colab**, das eine oder mehrere Webseiten automatisch durchgeht und alle Unterseiten findet, die über eine **301-Weiterleitung** umgeleitet werden. Am Ende gibt es die Übersicht direkt im Browser und als fertige **Excel-Tabelle**.

## Wofür ist das Tool gedacht?

Unterseiten, die über eine Weiterleitung auf ihr eigentliches Ziel springen, bremsen Webseiten unnötig aus und kosten Sichtbarkeit bei Google. Das Tool hilft dir dabei, **schnell einen Überblick zu bekommen, welche internen Links veraltet sind** und direkt auf die finale Zieladresse angepasst werden sollten. Außerdem vermeidest du mit dieser Übersicht etwaige Weiterleitungsschleifen, da du schnell überprüfen kannst, ob eine bestimmte Seite bereits eine 301-Weiterleitung integriert hat.

## Was das Tool kann

- **Einfach zu bedienen:** Kein Code-Anpassen nötig – Webadressen einfach ins Eingabefeld kopieren und starten.
- **Prüft mehrere Webseiten in einem Rutsch:** Du kannst eine einzelne Domain oder eine ganze Liste untereinander eintragen (mit oder ohne `https://`).
- **Spart Zeit:** Ignoriert automatisch Bilder, PDFs und andere Mediendateien und begrenzt die Prüfung auf Wunsch auf eine feste Seitenanzahl pro Webseite.
- **Übersichtliche Ausgabe:** Zeigt alle gefundenen Weiterleitungen direkt als Tabelle ohne doppelte Einträge und lädt die Ergebnisse automatisch als Excel-Datei (`.xlsx`) herunter.

## So funktioniert's

1. Klicke oben auf **„Open in Colab“**.
2. Klicke auf den **Play-Button**, um das Eingabefenster zu öffnen.
3. Trage deine **Webadresse(n)** ein (eine pro Zeile, z. B. `beispiel.de`).
4. Stelle bei Bedarf ein, wie viele Unterseiten pro Webseite maximal geprüft werden sollen (Standard: `50`) und wie die Excel-Datei heißen soll.
5. Klicke auf **„🚀 301-Check starten“**.

Sobald der Durchlauf fertig ist, erscheint die Tabelle und der Download der Excel-Datei startet automatisch.

## Was steht in der Excel-Tabelle?

| Spalte | Bedeutung |
| :--- | :--- |
| **Haupt-Domain** | Die geprüfte Webseite |
| **Quell-URL (301)** | Der gefundene Link, der weitergeleitet wird |
| **Statuscode** | Der erkannte Weiterleitungs-Code (`301`) |
| **Ziel-URL (Weiterleitung)** | Die eigentliche Zielseite, auf die der Link weiterleitet |

## Gut zu wissen

- Du brauchst nur ein normales **Google-Konto**, um das Tool in Google Colab zu nutzen.
- Wenn du das Notebook selbst auf GitHub speicherst, klicke vorher auf **Edit → Clear all outputs**, damit keine eigenen URLs oder Ergebnisse mitgespeichert werden.
