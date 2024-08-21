# Importverzeichnisse
Das Verzeichnisse, die von OptiGDT hinsichtlich neu eintreffender GDT-Dateien überwacht werden, um diese dann in optimierter Form an das Praxisverwaltungssystem weiterleiten zu können. Unter Windows ist auch die Angabe von UNC-Pfaden möglich. Neben dem primären lässt sich optional ein sekundäres Importverzeichnis definieren.
## Primär
Das primäre Importverzeichnis ist zwingend erforderlich um die Verzeichnisüberwachung aktivieren zu können. Falls das Verzeichnis nicht existiert, kann die Überwachung nicht gestartet werden. Dieses Verzeichnis sollte in den GDT-Einstellungen der externen Geräte als Exportverzeichnis angegeben werden.
## Sekundär
Möglicherweise ist die Angabe eines zweiten Importverzeichnisses notwendig, z. B. wenn sich das Verzeichnis innerhalb des externen Gerätes befindet und nicht als Teil der lokalen Datei- oder Netzwerkstruktur konfiguriert werden kann. Die Existenz des sekundären Importverzeichnisses wird im Gegensatz zum primären nicht für den Start der Verzeichnisüberwachung vorausgesetzt.
## Existenz des sekundären Importverzeichnisses im Hintergrund prüfen
Durch Aktivierung dieser Option überprüft OptiGDT bei aktivierter Verzeichnisüberwachung im Hintergrund alle drei Sekunden die Existenz des sekundären Importverzeichnisses. Diese Funktion ist sinnvoll, falls sich das Importverzeichnis innerhalb eines externen Gerätes befindet, das nicht permanent aktiviert bzw. online ist.

# Zeichensatz
Auswahl der laut GDT-Schnittstellendefinition zur Verfügung stehenden Zeichensatzkodierungen. Die ausgewählte Kodierung wird beim Öffnen einer GDT-Datei bzw. bei der Template-Erstellung im Editor verwendet. Beim Auslesen über das Importverzeichnis empfangener GDT-Dateien spielt diese Einstellung keine Rolle, da hierbei immer die in der empfangenen GDT-Datei verwendete Zeichensatzkodierung angewendet wird (sofern Feldkennung 9206 vorhanden).

# Beispiel
![gdtEinstellungen](https://github.com/user-attachments/assets/36ae3cdb-79e2-4854-b9ef-f2167aefd72f)

