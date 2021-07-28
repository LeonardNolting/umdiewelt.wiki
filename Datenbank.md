# Anbieter
Aufgrund der einfachen (serverless, client-side) Benutzung und Realtime-Kompatibilität setzt dieses Projekt auf Googles NoSQL [Firebase Realtime Database](https://firebase.google.com/docs/database).

Anders als konventionelle Datenbanken, ist diese nicht aus Tabellen, Spalten, Zeilen, usw. aufgebaut, sondern [ist letztendlich JSON](https://firebase.google.com/docs/database/web/structure-data#how_data_is_structured_its_a_json_tree).

# Struktur
Um den Code besser verstehen zu können, wird in diesem Abschnitt die Struktur der Datenbank erklärt.
Dabei werden zur besseren Orientierung die Top-Level-Schlüssel in Klammern erwähnt.

## Grundlegend
Es werden primär Eintragungen gespeichert (`strecken`).

Zur Unterteilung dieser in Schüler, Klassen und Schulen, werden diese separat gespeichert (`fahrer`, `klassen`, `schulen`).

Für ein möglichst schnelles First Meaningful Paint wird die insgesamt gefahrene Strecke **nicht** berechnet, sondern gesondert aufgeführt (`strecke`).

## Zusätzlich
Weiterhin werden Daten gesammelt, die der Benutzererfahrung dienen oder später analysiert werden können.

Um dem Benutzer die Eingabe sich wiederholender Orte zu erleichtern, werden diese, zusammen mit der Häufigkeit der Benutzung, abgespeichert (`orte`).
Dann können ihm beispielsweise die drei am häufigsten benutzten Orte jeweils zur Auswahl angezeigt werden.

Außerdem können die Koordinaten einer Strecke gespeichert werden, sofern diese bekannt sind (der Benutzer die Kilometeranzahl nicht direkt eingibt, sondern berechnen lässt). Da allerdings die [Antwort des Distance Matrix Service](https://developers.google.com/maps/documentation/javascript/distancematrix?hl=de#distance_matrix_responses) keine Koordinaten beinhaltet, sondern nur die angegebenen Adressen, wird dieses Feld (`routen`) momentan **nicht** benutzt.

## Anmerkungen
(Zeitlich) Eindeutige Schlüssel werden über die JavaScript-API [generiert](https://firebase.google.com/docs/database/web/lists-of-data?hl=en#append_to_a_list_of_data), sodass von mehreren Orten aus gleichzeitig Listen-Einträge konfliktlos eingetragen werden können.

Die hier umgesetzte Denormalisierung der Struktur ist beabsichtigt und [Best Practice bei NoSQL](https://firebase.google.com/docs/database/web/structure-data?hl=en#best_practices_for_data_structure).

Zur Query-Optimierung werden in den Sicherheitsregeln der Datenbank einige Felder vorab [geindexed](https://firebase.google.com/docs/database/security/indexing-data?hl=en).

Alle Längen werden in Metern gespeichert.

Beim Aktualisieren der `strecke`-Schlüssel muss Gleichzeitigkeit beachtet werden, sodass diese Werte immer richtig bleiben. Dieses Problem kann entweder durch sog. [Transactions](https://firebase.google.com/docs/database/web/read-and-write?hl=en#save_data_as_transactions) oder durch [Atomic Server-side Increments](https://firebase.google.com/docs/database/web/read-and-write?hl=en#atomic_server-side_increments) gelöst werden.

## Beispiel
Die hier benutzten Schlüssel dienen nur zur Veranschaulichung und sehen eigentlich anders aus.
```json
{
	"strecke": 10000000,
	"schulen": {
		"schuleEins": {
			"name": "Gymnasium Höchstadt",
			"strecke": 51000
		}
	},
	"klassen": {
		"klasseEins": {
			"schule": "schuleEins",
			"name": "9D",
			"strecke": 456
		}
	},
	"fahrer": {
		"fahrerEins": {
			"klasse": "klasseEins",
			"name": "Leonard Nolting",
			"strecke": 24
		}
	},
	"strecken": {
		"streckeEins": {
			"fahrer": "fahrerEins",
			"laenge": 24,
			"zeitpunkt": 125480971
		}
	},

	"routen": {
		"streckeEins": {
			"von": {
				"lat": 49,
				"lng": 11
			},
			"zu": {
				"lat": 49.5,
				"lng": 11.5
			}
		},
		"streckeDrei": {
			"von": {
				"lat": 49,
				"lng": 11
			},
			"zu": {
				"lat": 49.5,
				"lng": 11.5
			}
		}
	},

	"orte": {
		"fahrerEins": {
			"Gymnasium Höchstadt a. d. Aisch": 5,
			"Am Hopfengarten 5": 3,
			"Eiffelturm": 1,
			"Eisdiele Höchstadt": 1
		}
	}
}
```