Erläuterungen wichtiger branches:
- master: aktuelle Version, auf dem Server, stabil
- vorschau: zum Zeigen möglicher Änderungen, nicht stabil
- start: enthält Änderungen, die vor dem "Produktionsstart" (Start der 1. Saison) in master gemerged werden müssen (Hintergrund: um lokal die Datenbank usw. testen zu können, habe ich manche Anzeigen "hart" (im Code) auf 0 gesetzt, sodass diese nicht auf der Hauptseite angezeigt werden)
- rewrite: mögliche komplett neue Version in der Zukunft, wird Framework benutzen, wahrscheinlich neu designed werden usw. (s. https://github.com/LeonardNolting/umdiewelt/issues/24)