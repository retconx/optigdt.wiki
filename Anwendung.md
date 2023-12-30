Diese Seite befindet sich im Aufbau…


# Template-Erstellung
Vor der eigentlichen Nutzung von OptiGDT müssen die Templates für die zukünftig zu optimierenden GDT-Dateien erstellt werden.
## 1. Öffnen der GDT-Darei
Über den Menüpunkt _GDT-Datei -> Öffnen_ wird die zu bearbeitende GDT-Datei geladen und im OptiGDT-Hauptfenster geöffnet. Die GDT-Datei erscheint doppelt in zwei Listen. Die linke Liste enthält die unveränderte Original-Datei und dient dem Vergleich mit der in der linken Liste dargestellten bearbeiteten Datei.
## 2. Bearbeiten der GDT-Datei
Über das Menü _Optimierung_ oder die Optimierungs-Buttons ganz rechts stehen die folgenden Optimierungen zur Verfügung:
### a. Zeile hinzufügen
Mit dieser Funktion wird der GDT-Datei eine Zeile hinzugefügt. Nach Angabe der Feldkennung kann der Inhalt festgelegt werden. Dieser kann entweder ein beliebiger feststehender Text oder der variable Inhalt einer anderen in der GDT-Datei vorkommenden Zeile sein. Letzteres wird in OptiGDT als _Variable_ bezeichnet. Über das Auswahlfeld _Verfügbare Feldkennungen/Inhalte_ kann eine Zeile der GDT-Datei ausgewählt werden, deren Inhalt als Text (_Button T_) oder Variable (_Button V_) in den Inhaltstext an beliebiger Position eingefügt werden kann. Eine Variable wird in der Form ${FKxxxx} eingetragen.

![Screenshot 2023-12-30 223032](https://github.com/retconx/optigdt/assets/97043467/4b972160-c4a6-4c10-bc56-d638a8094a9d)


Die Arbeitsweise von OptiGDT lässt sich in vier Schritte unterteilen:
1. Überwachung des OptiGDT-Importverzeichnisses hinsichtlich eintreffender GDT-Dateien
2. Prüfung, ob ein zur GDT-Datei passendes Template existiert
3. Bearbeitung/Optimierung der GDT-Datei durch Anwendung des Templates
4. Speichern der bearbeiteten GDT-Datei in das Importverzeichnis des Praxisverwaltungssystems