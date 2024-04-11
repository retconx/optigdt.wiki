# Templates
## Standard-Verzeichnis
Verzeichnis, in dem die für die Optimierungsvorgänge erforderlichen Templates gespeichert werden. Falls mehrere OptiGDT-Versionen innerhalb eines Praxisnetzwerks laufen, bietet sich hierfür eine Netzwerkfreigabe an. Die Anfertigung eines Backups des Standard-Templateverzeichnisses ist ratsam.

## Verzögerung bis zur Bearbeitung [Sekunden]
Zeit in Sekunden, die gewartet werden soll, bis OptiGDT eine neu erkannte GDT-Datei einliest und bearbeitet (Standardwert: 3).
Sobald eine neue GDT-Datei im OptiGDT-Import/ -Überwachungsverzeichnis gespeichert wird, versucht OptiGDT diese einzulesen und zu bearbeiten. Handelt es sich um eine umfangreichere Datei, kann es zu einem Ein-/ Ausgabekonflikt kommen, da OptiGDT versucht, die möglicherweise noch nicht vollständig gespeicherte Datei einzulesen. Um diesen Konflikt zu vermeiden, ist das Einhalten einer Wartezeit von zwei bis drei Sekunden sinnvoll, bevor die Bearbeitung durch OptiGDT beginnt.

# Test ändern/entfernen, Befund aus Text
## Maximale Anzahl Eindeutigkeitskriterien
Maximale Anzahl an Kriterien, die zur eindeutigen Identifizierung eines Tests innerhalb einer GDT-Datei ausgewählt werden kann (Standardwert: 3).
Zum Bearbeiten/Entfernen eines Tests oder zur Verwendung eines Testergebnisses in einer individuell erzeugten Befundzeile muss der Test innerhalb der GDT-Datei eindeutig identifizierbar sein. Neben dem Test-Ident (Feldkennung 8410) können hierfür auch weitere Kriterien, z. B. das Probenmaterial-Ident (Feldkennung 8428) herangezogen werden.

## Maximale Anzahl Änderungen pro Test
Maximale Anzahl der zu ändernden Testinhalte (Standardwert: 2, z. B. für Test-Bezeichung und Test-Einheit).

# Test aus 6228-Zeile
## Maximale Anzahl 6228-Spalten
Maximale Anzahl an Spalten, in die ein formatierter Erebnistext (Feldkennung 6228) unterteilt werden kann (Standardwert: 6).

# Allgemein
## Dezimalkomma statt -punkt in Befund (6220)
Ist diese Option aktiviert, werden Dezimalpunkte im Befundtext (Feldkennung 6220) in Kommas gewandelt.

# Beispiel
![einstellungenOptimierung](https://github.com/retconx/optigdt/assets/97043467/d63f0cae-7882-4828-aade-5a57ad748fe8)


