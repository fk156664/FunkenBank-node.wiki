Bringe das Zeugnis Schrittweise nach NF3:

![Bild](https://github.com/user-attachments/assets/ee3cda15-3ddf-49f3-82a3-b49cb704ce2c)


Vorgehen: Alle Attribute werden gesammelt:

## Bringe die Tabelle nach 1NF!


````
1NF_Zeugnis(_Vorname_, _Nachname_, _Schuljahr_, _Halbjahr_, _Geburtsdatum_, _Fächer_, Geburtsort, Beruf, Fachklasse, Fehlstd, UnetschuFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klkassenleitung, Bemerkung, Ausstellungsort, Lernbereich)
````

##Bringe die Tabelle nach 2NF!


````
1NF_Zeugnis(_Vorname_, _Nachname_, _Schuljahr_, _Halbjahr_, _Geburtsdatum_, _Fächer_, Geburtsort, Beruf, Fachklasse, Fehlstd, UnetschuFehlstd, Noten, Zeugnisdatum, Bestanden, Schulleitung, Klassenleitung, Bemerkung, Ausstellungsort, Lernbereich)

2NF_Student(_Vorname_, _Nachname_ , _Geburtsdatum_, Geburtsort)
2NF_Zeugnis(_Vorname_, _Nachname_ , _Geburtsdatum_, _Zeugnisdatum_, Fehlstd, UnentschuFehlstd, Bestanden, Schulleiter, Bemerkung, Ausstellungsort)
2NF_Klasse(_Schuljahr_,_Fachklasse_, Beruf, Klassenleitung)
2NF_ZeugnisFach(_Vorname_, _Nachname_ , _Geburtsdatum_, _Zeugnisdatum_, _Fächer_ Note)
2NF_Fach(_Fach_, Lernbereich)


##Bringe die Tabelle nach 3NF!


````
3NF_








````
