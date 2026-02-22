# A. Template-Erstellung
Vor der eigentlichen Nutzung von OptiGDT müssen die Templates (Optimierungs-„Anleitungen“) für die zukünftig zu optimierenden GDT-Dateien erstellt werden.
## 1. Öffnen der GDT-Datei
Über den Menüpunkt _GDT-Datei -> Öffnen_ wird die zu bearbeitende GDT-Datei geladen und im OptiGDT-Hauptfenster geöffnet. Die GDT-Datei erscheint doppelt in zwei Listen. Die linke Liste enthält die unveränderte Original-Datei und dient dem Vergleich mit der in der rechten Liste dargestellten bearbeiteten Datei. Zu beachten ist, dass ausschließlich Dateien mit den Endungen _.gdt_ oder _.001_ - _.999_ geöffnet werden können. Gegebenenfalls muss dies in den GDT-Einstellungen des jeweiligen externen Gerätes festgelegt werden.
## 2. Bearbeiten der GDT-Datei
Über das Menü _Optimierung_ oder die Optimierungs-Buttons ganz rechts stehen die folgenden Optimierungen zur Verfügung:
### a. Zeile hinzufügen

![OptimierungZeileHinzufuegen](https://github.com/user-attachments/assets/cacf76ac-1890-434d-a3a6-498ca5d96300)

Mit dieser Funktion wird der GDT-Datei eine Zeile hinzugefügt. Nach Angabe der Feldkennung kann der Inhalt festgelegt werden. Dieser kann entweder ein beliebiger feststehender Text oder der variable Inhalt einer anderen in der GDT-Datei vorkommenden Zeile sein. Letzteres wird in OptiGDT als _Variable_ bezeichnet. Über das Auswahlfeld _Verfügbare Feldkennungen/Inhalte_ kann eine Zeile der GDT-Datei ausgewählt werden, deren Inhalt als Text (_Button T_) oder Variable (_Button V_) in den Inhaltstext an beliebiger Position eingefügt werden kann. Eine Variable wird in der Form ${FKxxxx} eingetragen. Soll die hinzugefügte Zeile vor oder nach einer bestehenden Zeile erscheinen, kann dies in der Zeile _Einfügen vor/nach x. Vorkommen von Feldkennung xxxx_ festgelegt werden. Wird hier keine Feldkennung eingetragen, wird die hinzugefügte Zeile an das Ende der GDT-Datei gehängt. Nach Klick auf _Ok_ erscheint die hinzugefügte Zeile farbig hinterlegt in der bearbeiteten GDT-Datei.

![Screenshot 2023-12-30 231715](https://github.com/retconx/optigdt/assets/97043467/31f8812e-50e5-40d0-bcc0-c59ab48209a1)

### b. Zeile ändern

![Screenshot 2024-01-01 145725](https://github.com/retconx/optigdt/assets/97043467/19556bb6-77f5-432b-a467-f9493dec5679)

Mit dieser Funktion kann der Inhalt einer GDT-Zeile oder aller GDT-Zeilen einer Feldkennung  (durch Setzen eines Häkchens bei _Alle Zeilen_) geändert. Über das Auswahlfeld _Zeile_ wird die zu ändernde Zeile angezeigt. Im Textfeld _Neuer Inhalt_ kann der geänderte Inhalt eingetragen werden. Dabei besteht auch die Möglichkeit, Variablen einzufügen (wie unter _a. Zeile einfügen_ beschrieben). In der bearbeiteten GDT-Datei wird der geänderte Inhalt farbig hinterlegt dargestellt.

![Screenshot 2024-01-01 145829](https://github.com/retconx/optigdt/assets/97043467/cbefb011-4109-4fe3-a010-5b02d345f18f)

### c. Zeile entfernen

![Screenshot 2023-12-30 231056](https://github.com/retconx/optigdt/assets/97043467/9cb4ebfe-3056-434e-9003-9c8274064c9f)

Mit dieser Funktion wird eine GDT-Zeile oder alle GDT-Zeilen einer Feldkennung (durch Setzen eines Häkchens bei _Alle Zeilen_) entfernt. In der bearbeiteten GDT-Datei wird der Inhalt einer entfernten Zeile durchgestrichen dargestellt.

![Screenshot 2023-12-30 231252](https://github.com/retconx/optigdt/assets/97043467/6c018737-4717-40c9-adad-ef228e8643e3)

### d. Test ändern

![Screenshot 2023-12-30 232442](https://github.com/retconx/optigdt/assets/97043467/0559cf0f-d913-4faa-8d61-e0205b971322)

Mit dieser Funktion können die Inhalte eines Tests (Feldkennungen 8410, 84xx…) geändert werden. Beispielsweise kann die Testeinheit von _Schläge/min_ auf _/min_ geändert werden. Unter _Eindeutigkeitskriterien_ können für mehrere Feldkennungen Kriterien angegeben werden, die den Test eindeutig innerhalb der GDT-Datei beschreiben. In den meisten Fällen wird die Angabe des Test-Idents (Feldkennung 8410) ausreichend sein. Falls dem nicht so ist, können die Inhalte weiterer Feldkennungen als Kriterien angegeben werden. Dabei besteht auch die Möglichkeit, Variablen einzufügen (wie unter _a. Zeile einfügen_ beschrieben). In der bearbeiteten GDT-Datei wird der geänderte Testinhalt farbig hinterlegt dargestellt.
<br/><br/> Original:
<br />![Screenshot 2023-12-30 232903](https://github.com/retconx/optigdt/assets/97043467/6ed46370-aea4-4701-bf85-821819d9f724)

Bearbeitet:
<br />![Screenshot 2023-12-30 232527](https://github.com/retconx/optigdt/assets/97043467/1bce7be7-1682-4366-8347-34d56f79ade9)

### e. Test entfernen

![Screenshot 2023-12-31 073418](https://github.com/retconx/optigdt/assets/97043467/fc531a53-d500-4c6a-bdee-31511a979da4)

Mit dieser Funktion kann ein Test (Feldkennungen 8410, 84xx…) entfernt werden. Dafür müssen entsprechende Eindeutigkeitskriterien festgelegt werden (wie unter _c. Test ändern_ beschrieben). In der bearbeiteten GDT-Datei wird der entfernte Test durchgestrichen dargestellt.

![Screenshot 2023-12-31 073618](https://github.com/retconx/optigdt/assets/97043467/f2895362-0b6a-4b94-9956-bb5b7c6ff2cd)

### f. Test aus 6228-Zeile
Mit dieser Funktion kann aus einem formatierten Ergebnistext (Feldkennung 6228) ein Test, bestehend aus Test-Ident (Feldkennung 8410), Test-Bezeichnung (Feldkennung 8411), Test-Ergebnis (Feldkennung 8420), sowie Test-Einheit (Feldkennung 8421) erzeugt und der GDT-Datei hinzugefügt werden. Kenntnisse über sogenannte _Reguläre Ausdrücke_ werden vorausgesetzt (siehe z. B. [hier](https://dpunkt.de/produkt/einstieg-in-regulaere-ausdruecke/)).
<br />Unter _6228-Erkennung_ wird im ersten Schritt die entsprechende 6228-Zeile über das Auswahlfeld ausgewählt. Anschließend werden die Ergebnisse der Zeile, die meist durch eine unterschiedliche Anzahl von Leerzeichen voneinander getrennt sind, in Spalten eingeteilt. Dazu müssen im Textfeld _Trennzeichen_ ein oder mehrere Trennzeichen möglichst in Form eines regulären Ausdrucks angegeben werden. In den Spalten-Aufteilungsfeldern kann das Ergebnis der Aufteilung in Echtzeit überprüft werden. Der reguläre Ausdruck sollte so gewählt werden, dass eine Spalte eine eindeutige Bezeichnung, die in keiner anderen 6228-Zeile der GDT-Datei vorkommen darf, und eine andere Spalte dass gewünschte Ergebnis enthält. In den Textfeldern _Erkennungstext_ und _Erkennungsspalte_ können der eindeutige Erkennugstext sowie die Spalte, in der sich dieser befindet, angegeben werden. In den Spalten-Aufteilungsfeldern wird der Erkennungstext grün hinterlegt. Sobald die Erkennung eindeutig ist, wird dies durch Anzeige eines grünen Häkchens bei _Erkennung eindeutig_ angezeigt. Existiert kein Erkennungstext, mit dem die 6228-Zeile eindeutig innerhalb der GDT-Datei zu identifizieren ist, kann die Reihenfolge des Vorkommens des Erkennungstextes innerhalb der GDT-Datei zur Identifizierung verwendet werden. Gegebenenfalls wird die Nummer des Vorkommens im Textfeld _tes Vorkommen innerhalb der GDT-Datei_ angezeigt. Um diese Funktion zu nutzen, darf die Checkbox _Eindeutigkeit erzwingen_ nicht angehakt sein.
<br />Im zweiten Schritt wird unter _Test-Definition_ der zukünftige Test definiert. Dafür ist die Angabe eines innerhalb der GDT-Datei eindeutigen Test-Idents, einer Testbezeichnung sowie einer Test-Einheit erforderlich. Das Test-Ergebnis ergibt sich aus der im Textfeld _Ergebnisspalte_ eingetragenen Spalte der ausgewählten 6228-Zeile (in den Spalten-Aufteilungsfeldern blau hinterlegt). In der bearbeiteten GDT-Datei wird der hinzugefügte Test farbig hinterlegt dargestellt.

![testaus6228](https://github.com/user-attachments/assets/66829c55-67cb-4787-8669-fa626ed080c0)

![Screenshot 2023-12-31 074953](https://github.com/retconx/optigdt/assets/97043467/5bf8d0a2-2a1c-46bd-9433-704e62033b02)

Über den Button _Ergebnis anpassen..._ kann das aus der 6228-Zeile ausgelesene Test-Ergebnis für den Eintrag ins PVS angepasst werden. Zum Beispiel könnte die Ergebnisse _Ja_ und _Nein_ in _1_ und _0_ geändert werden.

![testergebnisAnpassen](https://github.com/user-attachments/assets/b90b9a65-75a2-41a4-b2d2-a3623c1f17b0)


### g. Befund aus Test

![Unbenannt1](https://github.com/retconx/optigdt/assets/97043467/bdeb679a-11ce-4187-8a2a-72c15257d398)

Mit dieser Funktion kann eine individuelle Befundzeile (Feldkennung 6220) erzeugt werden, die beliebige in der GDT-Datei vorkommende Testergebnisse (Feldkennungen 8420) enthält. Auch mit der Optimierungsfunktion "Test aus 6228-Zeile" erzeugte Tests stehen zur Verfügung. Im Textfeld _Alternative Feldkennung_ kann eine Alternative zur Standardfeldkennung 6220 angegeben werden.
<br /> In einem ersten Schritt werden zunächst unter _Testübernahme definieren_ - _Eindeutigkeitskriterien_ für einen Test, dessen Ergebnis in die Befundzeile übernommen werden soll, Eindeutigkeitskriterien festgelegt (wie unter _c. Test ändern_ beschrieben). Anschließend werden unter _Platzhalter_ die Feldkennung des Testinhalts (in der Regel 8420 für das Test-Ergebnis) sowie eine Platzhalter-Bezeichnung, die für den Inhalt dieser Feldkennung steht, angegeben. Durch den Button _Den Testübernahmen hinzufügen_ wird dieser Platzhalter dem Listenfeld _Testübernahmen_ hinzugefügt. Eine solche Testübernahme kann beliebig oft erfolgen. Zu beachten ist, dass die Platzhalter-Bezeichnungen eindeutig sein müssen.
<br />Im zweiten Schritt wird unter _Befundzeile_ der gewünschte Befundtext eingetragen. Die zuvor definierten Testübernahme-Platzhalter können durch Klick auf den Button _Testübernahme einfügen_ in der Form _${&lt;Platzhalter-Bezeichnung&gt;}_ an die aktuelle Cursorposition übernommen werden. Durch Einfügen zweier Schrägstriche "//" kann ein Zeilenumbruch provoziert werden. In der bearbeiteten GDT-Datei entspricht dies einer zusätzlichen 6220-Zeile.

![Unbenannt2](https://github.com/retconx/optigdt/assets/97043467/43b722ad-53d2-445d-a548-1f79dc6e6744)

### h. Inhalte zusammenführen

<img alt="OptimierungInhalteZusammenführen_1" src="https://github.com/user-attachments/assets/823be402-c25d-47d3-90fe-daef981171a8" />

Mit dieser Funktion können Inhalte einer Feldkennung zusammengeführt werden. Ein Anwendungsbeispiel sind die Entfernung ungewünschter Zeilenumbrüche von ins PVS übermittelten Befundtexten (Feldkennung 6220). Über die Combobox _Zeichen einfügen_ kann zwischen den zusammengeführten Zeilen ein Leerzeichen (" "), ein Komma(", ") oder ein Strichpunkt ("; ") eingefügt werden. In der bearbeiteten GDT-Datei werden zusammengeführte Inhalte farbig hinterlegt dargestellt.

![Screenshot 2023-12-31 091530](https://github.com/retconx/optigdt/assets/97043467/4d7a0f1a-f288-4ca3-ba1d-72c715ad15ad)

Bearbeitet:

<img alt="OptimierungInhalteZusammenführen_2" src="https://github.com/user-attachments/assets/c0caaa5b-7479-4ceb-a7f7-c27a3e03ce9a" />
<br /><br />Ein weiteres Anwendungsbeispiel ist die Situation, in der der Befundtext in mehreren, in der Regel unübersichtlich formatierten 6228-Zeilen übertragen wird. Diese Zeilen können unter optionaler Definition einer Beginn- und Ende-Zeile zusammengeführt und in einer neuen Feldkennung (z. B. 6220) an das PVS übertagen werden. Die Definition einer Beginn- oder Ende-Zeile erfordert jeweils die Angabe der Feldkennung und eines innerhalb der GDT-Datei eindeutigen Inhalts (Regulärer Ausdruck möglich). Durch Setzen der Häkchen _Inkludiert_ wird die jeweilige Begrenzungszeile in die Zusammenführung einbezogen. Optional können Leerzeichen am Anfang/Ende einer zusammengeführten Zeile entfernt werden oder zwischen den zusammengeführten Zeilen ein Zeichen eingefügt werden.
<br /><br /><img alt="OptimierungInhalteZusammenführen_3" src="https://github.com/user-attachments/assets/3f76a80a-1d48-435a-9d4a-5464c491beb9" />

Bearbeitet:

<img alt="OptimierungInhalteZusammenführen_4" src="https://github.com/user-attachments/assets/232e7ac4-19c4-4262-9d47-4bb2e9ed3609" />


### i. PDF-Datei hinzufügen

![OptimierungPdfHinzufügen](https://github.com/user-attachments/assets/6b00941b-81f1-4bf5-887b-50de1261d344)

Einige externe Geräte bieten die Möglichkeit, eine Befundzusammenfassung als PDF-Datei zu erzeugen; allerdings ohne die Option, diese automatisch mittels GDT an das PVS zu übertragen. Häufig muss die PDF-Datei gespeichert und anschließend als Dokument in das PVS importiert werden.
<br />Mit der OptiGDT-Funktion _PDF-Datei hinzufügen_ kann dieser Vorgang automatisiert werden. Dazu muss unter _Originaldatei_ das Verzeichnis und der Name der vom externen Gerät gespeicherten PDF-Datei angegeben werden. Dabei besteht die Möglichkeit, das Untersuchungsdatum und/oder die Untersuchungszeit als Variable einzufügen. Das Datums-/ Uhrzeitformat kann über die entsprechende Combobox ausgewählt und anschließend über den Button _V_ als Platzhalter eingefügt werden. In Situationen, in denen die GDT-Datei eine sequentielle Endung hat (.001 - .009) und der Name der Name der originalen PDF-Datei die dreistellige Ziffernfolge der Dateiendung enthält, kann auch diese mit dem Button _###_ als Platzhalter eingefügt werden.
<br />Unter _Übertragene Datei_ wird der Name angegeben, unter dem das PDF-Dokument in der Karteikarte des PVS erscheinen soll. Ferner kann die Bezeichnung des Dateiformats, unter der die PDF-Datei übertragen werden soll angegeben werden (standardmäßig _PDF_). Diese Funktion ist nützlich, wenn das Praxisverwaltungssystem die Option bietet, empfangene PDF-Dateien abhängig von der Dateiformatsbezeichnung (GDT-Feldkennung 6303) unterschiedlichen Karteikarten-/ Archivierungskategorien zuzuordnen (z. B. MEDICAL OFFICE). 
<br />Zu beachten ist, dass die PDF-Datei VOR der Übertragung der GDT-Datei an das PVS im angegebenen Verzeichnis unter dem angegebenen Namen gespeichert sein muss gespeichert werden muss. Andernfalls kann keine Übertragung der PDF-Datei stattfinden. In der bearbeiteten GDT-Datei werden die hinzugefügten Zeilen farbig hinterlegt dargestellt.

Bearbeitet:
<br />
![OptimierungPdfHinzufügen2](https://github.com/retconx/optigdt/assets/97043467/1bc834e9-b1d0-410f-96cf-768f0d9edb0a)

### j. Test aus Größe/Gewicht/BMI

<img alt="OptimierungTestAusGgb" src="https://github.com/user-attachments/assets/a2b36998-08d5-40a2-a611-65bdc153f679" />

Die von einem externen Gerät gemessenen Körpergröße und/oder Körpergewicht werden in der Regel über die Feldkennungen 3622 und 3623 per GDT an das PVS übertragen. Falls zusätzlich oder stattdessen eine Übertragung dieser Messwerte als Tests (Feldkennungen 84xx) erfolgen soll, ist dies mit dieser Optimierungsfunktion möglich. Falls sowohl die Körpergröße als auch das Körpergewicht übermittelt werden, berechnet OptiGDT zusätzlich den Body-Mass-Index (BMI) und erzeugt dafür ebenfalls einen Test. Im entsprechenden Dialogfenster müssen ein jeweils eindeutiger Test-Ident sowie eine beliebige Test-Bezeichnung eingetragen werden. Optional können für die erzeugten Tests die Größen-/ Gewichtseinheiten wunschgemäß angepasst (m/cm bzw. kg/g).<br />Durch Setzen der Häkchen bei _Größe-/ Gewicht-Zeile löschen_ werden die Zeilen mit den Feldkennungen 3622 bzw. 3623 in optimierten GDT-Datei entfernt. In der bearbeiteten GDT-Datei werden die hinzugefügten Tests farbig hinterlegt dargestellt.

Bearbeitet:
<br />
<img alt="OptimierungTestAusGgb2" src="https://github.com/user-attachments/assets/dd079b54-fd92-43f3-b375-3c03857b2045" />

### Optimierungen bearbeiten und entfernen
Durch Klick mit der rechten Maustaste auf eine entsprechend gekennzeichnete bearbeitete GDT-Zeile erscheint ein Kontextmenü, über das die Optimierung bearbeitet oder entfernt werden kann. "Test aus 6228-Zeile"-Optimierungen können zusätzlich dupliziert werden.

## 3. Speichern des Templates
Durch Auswahl des Menüpunkts _Template -> Speichern_ werden sämtliche Optimierungen in einem Template (XML-Datei mit der Dateiendung .ogt) im Standard-Templateverzeichnis gespeichert. Dieses Verzeichnis muss zuvor in den [Optimierungs-Einstellungen](https://github.com/retconx/optigdt/wiki/Optimierungs%E2%80%90Einstellungen) festgelegt werden. Vor dem Speichern müssen im unteren Bereich des OptiGDT-Fensters die _Template-Infos_ ausgefüllt bzw. vervollständigt werden:
* Name: Eindeutiger Name, der das Template beschreibt (z. B. Ruhe-EKG oder ergometrie). Unter diesem Namen wird das Template im Standard-Templateverzeichnis gespeichert (Ruhe-EKG.ogt bzw. ergometrie.ogt).
* Gerätespezifisches Kennfeld: Das in der GDT-Schnittstellenbeschreibung definierte Kennfeld wird automatisch aus der geöffneten GDT-Datei übernommen (z. B. EKG01 für Ruhe-EKG).
* GDT-ID: Die in der GDT-Datei angegebene Geräte-ID (Feldkennung 8316) wird automatisch aus der geöffneten GDT-Datei übernommen.
* GDT-Dateiname: Der vom externen Gerät erzeugte Name der exportierten GDT-Datei wird automatisch übernommen.
* Immer ".gdt" als Exportdateiendung: Durch Setzen dieses Häkchens wird die Dateiendung einer von OptiGDT optimierten Datei immer auf _.gdt_ gesetzt.Beipsielsweise wird die Originaldatei _xyz.001_ nach der Optimierung unter dem Namen _xyz.gdt_ gespeichert. Die GDT-Einstellungen des PVS müssen entsprechend konfiguriert sein um Im-/ Exportkonflikte zu vermeiden.
* Exportverzeichnis: Hier ist über den Button _…_ das Verzeichnis auszuwählen, in das OptiGDT die GDT-Datei nach Anwendung des Optimierungs-Templates (die optimierte Version der GDT-Datei) speichern wird. Dieses Verzeichnis **muss mit dem Importverzeichnis des entsprechenden externen Gerätes in den GDT-Einstellungen des Praxisverwaltungssystems übereinstimmen**.
* Festlegung der Prüfungsrelevanz: Durch setzen der Häkchen bei _PR_ („PrüfungsRelevant“) wird festgelegt, ob eine Übereinstimmung des gerätespezifischen Kennfelds und/oder der GDT-ID der im Importverzeichnis erkannten GDT-Datei vor Anwendung des Templates vorausgesetzt wird. Hierdurch wird die Sicherheit erhöht, dass das richtige Template angewendet wird. Zu beachten ist, dass nicht alle GDT-Dateien eine GDT-ID enthalten. Eine Übereinstimmung des GDT-Dateinamens wird in jedem Fall vorausgesetzt.

Gleichzeitig mit dem Speichern des Templates wird die aktuell geöffnete GDT-Datei als Referenz-GDT-Datei im Verzeichnis %localappdata%\optigdt\gdtreferenzen (Windows) bzw. /Users/&#x003c;username&#x003e;/.config/optigdt/gdtreferenzen (MacOS/Linux) gespeichert.

Bereits gespeicherte Templates können über den Menüpunkt _Template -> Laden_ geladen werden. Wurde zuvor nicht eine dazu passende GDT-Datei geöffnet, versucht OptiGDT die entsprechende Referenz-GDT-Datei zu öffnen. Auf diese Weise können Templates jederzeit angepasst werden.
<br /> Über den Menüpunkt _Templates_ - _Templates verwalten_ werden alle bisher im Standard-Templateverzeichnis abgelegten Templates angezeigt.

![temlatesVerwalten](https://github.com/user-attachments/assets/d6443a4b-1bc4-4373-a053-f62a841ef58d)

Name, GDT-ID, gerätespezifisches Kennfeld, GDT-ID, GDT-Dateiname und Exportverzeichnis können hier entsprechend angepasst werden. Zu beachten ist, dass sich Änderungen auf die Erkennung von GDT-Dateien und deren Optimierung bzw. die Auswahl des richtigen Templates auswirken können.
<br /> Durch Setzen eines Häkchens unter dem Papierkorb-Symbol kann ein Template endgültig aus dem Standard-Templateverzeichnis gelöscht werden.
<br />Durch Klick auf den Button _Referenz-GDT-Dateiverzeichnis bereinigen_ können Referenz-GDT-Dateien, für die kein passendes Template mehr zur Verfügung steht, entfernt werden.
<br />**Hinweis:** Die Anfertigung eines Backups des Standard-Templateverzeichnisses ist ratsam.

# B. Nutzung der GDT-Verzeichnisüberwachung

Die Arbeitsweise von OptiGDT zur GDT-Dateioptimierung lässt sich in vier Schritte unterteilen:
1. Überwachung des OptiGDT-Importverzeichnisses hinsichtlich eintreffender GDT-Dateien
2. Prüfung, ob ein zur empfangenen GDT-Datei passendes Template existiert (Übereinstimmung von GDT-Dateiname, gerätespezifischem Kennfeld (optional) und GDT-ID (optional)
3. Bearbeitung/Optimierung der GDT-Datei durch Anwendung des Templates
4. Speichern der bearbeiteten GDT-Datei in das Importverzeichnis des Praxisverwaltungssystems

Durch Klick auf den Button _Verzeichnisüberwachung starten_ wird OptiGDGT „scharf geschaltet“ und überwacht nun das Importverzeichnis auf neu eintreffende GDT-Dateien. Befinden sich noch GDT-Dateien im Importverzeichnis, kann ausgewählt werden, ob diese bearbeitet werden oder gelöscht werden sollen. Die Größe des OptiGDT-Fenster wird automatisch minimiert.
<br />Durch Klick auf den Button _Verzeichnisüberwachung anhalten_ wird die Verzeichnisüberwachung gestoppt und es können beispielsweise Template-Anpassungen oder die Erstellung neuer Templates erfolgen.

## Direkter Start der Verzeichnisüberwachung
Sind alle notwendigen Templates angefertigt, kann OptiGDT direkt im Überwachungsmoduns gestartet werden. Hierzu dient das Programmstart-Argument _ue_.
<br />Unter Windows empfiehlt sich, eine Verknüpfung der Datei „optigdt.exe“ zu erstellen, in deren Eigenschaften im Textfeld „Ziel“ das Argument _ue_, getrennt durch ein Leerzeichen, an den Programmpfad angefügt werden kann. Die Verknüpfung kann nun in das Verzeichnis „%ProgramData%\Microsoft\Windows\Start Menu\Programs\Startup“ kopiert werden, so dass die Verzeichnisüberwachung automatisch beim Start von Windows ausgeführt wird.