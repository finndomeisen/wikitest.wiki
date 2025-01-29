# GitHub Wiki einrichten und mit Gist-Inhalten befüllen

## Ziel  
In dieser Anleitung lernst du, wie du ein GitHub Wiki erstellst und darin deinen Beispielcode sowie ein Bild aus einem Gist integrierst.

## Schritt 1: GitHub Wiki erstellen  

1. **Neues Repository erstellen**  
   - Gehe auf [GitHub](https://github.com/) und erstelle ein neues Repository mit dem Namen `wikitest`.  
   - Setze die Sichtbarkeit auf `public` oder `private`.  
   - Klicke auf `Create repository`.

2. **Wiki aktivieren**  
   - Navigiere zum Tab `Wiki` und klicke auf `Create the first page`.  
   - Füge eine kurze Beschreibung hinzu und speichere die Seite.

## Schritt 2: Beispielcode und Bild aus Gist einfügen  

1. **Beispielcode aus Gist integrieren**  
   - Öffne das Gist unter:  
     [https://gist.github.com/finndomeisen/810f429998e0a308219b7bc1a3390d32](https://gist.github.com/finndomeisen/810f429998e0a308219b7bc1a3390d32)  
   - Kopiere die Gist-URL und binde den Code mit folgendem Snippet ein:  
     ```html
     <script src="https://gist.github.com/finndomeisen/810f429998e0a308219b7bc1a3390d32.js"></script>
     ```

2. **Bild aus Gist hinzufügen**  
   - Kopiere die Bild-URL aus deinem Gist.  
   - Füge das Bild mit Markdown ein:  

     [Thomas Müller](https://image.gala.de/24121186/t/r1/v6/w960/r0.6667/-/thomas-mueller.jpg)
```html
     <img src="https://image.gala.de/24121186/t/r1/v6/w960/r0.6667/-/thomas-mueller.jpg"></script>
     ```

## Fazit  
Du hast erfolgreich ein GitHub Wiki eingerichtet und mit Inhalten aus einem Gist befüllt. Jetzt kannst du dein Wiki weiter ausbauen und für Dokumentationen nutzen.
