Cropper ist ein Processing-Sketch (z. B. für APDE), mit dem sich einfarbige Ränder automatisch von PNG-Bildern im Datenverzeichnis entfernen und die zugeschnittenen Ergebnisse unter einem Präfix speichern lassen.  
​Cropper durchsucht den data-Ordner nach PNG-Dateien, erkennt anhand des Pixels oben links die Randfarbe und schneidet das Bild exakt auf die Bounding Box der darin enthaltenen abweichenden Pixel zu.  
​Funktionen im Überblick:
​Stapelverarbeitung von PNGs: Erfasst automatisch alle .png-Dateien im Datenverzeichnis und überspringt bereits mit cropped_ versehene Dateien.  
​Automatische Randerkennung: Nutzt den Pixel oben links (0,0) als Referenz für den einfarbigen Rand und ermittelt die Grenzen des Inhalts.  
​Sichere Speicherung: Exportiert den zugeschnittenen Ausschnitt im ARGB-Format als cropped_<Dateiname> und lässt komplett einfarbige Bilder unverändert.  
​Konsolen-Rückmeldung: Gibt den Verzeichnispfad, den Fortschritt jeder Datei sowie die Anzahl verarbeiteter Bilder in der Konsole aus.  
