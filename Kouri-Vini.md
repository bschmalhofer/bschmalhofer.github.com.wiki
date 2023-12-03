# Notizen zu Kouri-Vini

## Wie tippe ich die komischen Buchstaben?

Folgendes gilt für meinen Laptop mit Linux, speziell Gnome, mit einer deutschen Tastatur.
Aktuell sind die Tasten für:

- ^ - U+0005E - CIRCUMFLEX ACCENT
- ´ - U+000B4 - ACUTE ACCENT
- ` - U+00060 - GRAVE ACCENT

als Deadkeys definiert. Also "\`" + "\`" = \`. Bzw "\`" + " " = \`. "\`" + "a" = à.
Die Tilde "~" und das einfache Hochkomma "'" sind keine Deadkeys. Sie werden ja für das Home-Verzeichnis und für Quotes dauernd gebraucht.

Die Feststelltaste, Caps Lock, ist als Compose Key definiert. Siehe https://help.ubuntu.com/community/ComposeKey und https://tuttle.github.io/python-useful/compose-key-cheat-sheet.html.
Einige Buchstaben sind auch über AltGr verfügbar, aber das lasse ich außen vor, ist zu verwirrend.

Die Liste der Buchstaben basiert auf [Ti Liv Kréyòl](https://sites.google.com/view/learnlouisianacreole/lessons/lesson-1).
Siehe auch [Louisiana Creole Alphabet (Updated)](https://www.youtube.com/watch?v=2iKAqEDkldc). Das Zirkumflex kann auf jeden Vokal sitzen.
Es wird nicht ausgesprochen, dient nur zur Unterscheidung von z.B. Mo (Ich) und Mô (Mein).
Nicht verwendet wird: **C** außer in **CH**, **Q**, **X**.-
Accent aigu, per Deadkey, dient zur Verstärkung: á, é, í, ó und ú.

* Æ - U+000C6 - LATIN CAPITAL LETTER AE: compose A E
* æ - U+000E6 - LATIN SMALL LETTER AE: compose a e
* Ç - U+000C7 - LATIN CAPITAL LETTER C WITH CEDILLA: compose , C
* ç - U+000E7 - LATIN SMALL LETTER C WITH CEDILLA: compose , c
* É - U+000C9 - LATIN CAPITAL LETTER E WITH ACUTE: deadkey, ändert Betonung
* é - U+000E9 - LATIN SMALL LETTER E WITH ACUTE: deadkey, ändert Betonung
* È - U+000C8 - LATIN CAPITAL LETTER E WITH GRAVE: deadkey, weicher
* è - U+000E8 - LATIN SMALL LETTER E WITH GRAVE: deadkey, weicher
* Ì - U+000CD - LATIN CAPITAL LETTER I WITH GRAVE: deadkey, weicher
* ì - U+000ED - LATIN SMALL LETTER I WITH GRAVE: deadkey. weicher
* Ñ - U+000D1 - LATIN CAPITAL LETTER N WITH TILDE: compose ~ N
* ñ - U+000F1 - LATIN SMALL LETTER N WITH TILDE: compose ~ n
* Ó - U+000D3 - LATIN CAPITAL LETTER O WITH ACUTE: deadkey, weicher
* ó - U+000F3 - LATIN SMALL LETTER O WITH ACUTE: deadkey, weicher
* Œ - U+00152 - LATIN CAPITAL LIGATURE OE: compose O E
* œ - U+00153 - LATIN SMALL LIGATURE OE: compose o e

## Medien

- Eine YouTube Liste: [Chanson-ye en Kouri-Vini](https://www.youtube.com/playlist?list=PLvHnA-b1FuqXeHJm6dFPzuJH0u5houTLb) 
- [Ti Liv Kréyòl](https://sites.google.com/view/learnlouisianacreole/lessons/lesson-1)
- [Diksonyær Kréyòl](https://www.louisianacreoledictionary.com/)
- [Kouri-Vini Fact Sheet](http://www.mylhcv.com/languages/2/)
- [Memrise](https://app.memrise.com/aprender/learn?course_id=1046984)
- [Taalibs Seite](https://rouganou.com/)
- Zona Linguaphile on Discord
- [Reddit](https://www.reddit.com/r/KouriVini/)
- [Mehr Resourcen](https://sites.google.com/view/kouri-vini/start-here/resources)

## Louisiana Kreol in 66 Sprachen

Extrahiert aus dem Debian Paket unicode-cldr-core_41-0.1_all.deb mit dem Befehl `grep -r '"lou"'  usr/share/unicode/cldr/`.

[lou_in_66_languages.txt](https://github.com/bschmalhofer/bschmalhofer.github.com/files/13323531/lou_in_66_languages.txt)



