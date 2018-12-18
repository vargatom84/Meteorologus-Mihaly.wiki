Welcome to the Meteorologus-Mihaly wiki!

Jelen dokumentum célja az alkalmazás működésének leírása.

**Az alkalmazás célja**

Az alkalmazás az aktuális hőmérséklettel, páratartalommal és légnyomással kapcsolatos adatokat jelenít meg, valamint rögzít SD kártyára.

**A fejlesztés**

A fejlesztés Python 3 programozási nyelv használatával történt.

**HW környezet**

* A program egy raspberry pi 3 b+-on fut [Link](https://www.rpibolt.hu/Raspberry-Pi-3-Model-B-Plus)
* Kijelző: 5inch HDMI LCD,  800x480
* [Kijelző Wiki](https://www.waveshare.com/wiki/5inch_HDMI_LCD_(H))
* Az alkalmazás automatikusan indul, de a frissítési periódus módosításához egérre van szükség
* Az adatok rögzítésére egy 16 GB-os SD kártyát használ az állomás

**Használat**

Az alkalmazás automatikusan elindul a raspberry pi bekapcsolása után, azaz ha a tápkábel csatlakoztatásra kerül.
Az indulás után a csatlakoztatott Sense Hat szenzortól információkat kérdez le és jelenít meg a GUI-n a futás során állítható időközönként. Ez induláskor 4 másodperc.
Az információ frissítésének ütemezésén módosítani szeretne, azt könnyedén megteheti a felhasználói felületen található beviteli mező segítségével, majd az "Apply" gomb megnyomásával érvényesíthető a beállítás.
A frissítés gyakoriságát másodpercben kell megadni, értéke minimum 1 és maximum 86400 lehet.
A program ellenőrzi a bevitt értéket és visszajelzést ad arról, ha az érték megfelelő és a módosítás megtörtént, valamint arról is, ha az érték nem megfelelő. Ekkor a program a régi frissítési időközzel működik tovább.
A módosítás sikerességéről/sikertelenségéről a felhasználói felületen és a szenzor LED mátrixán is értesítést kap.
Az SD kártyára történő rögzítés is ezen beállítás szerint történik.
A mentések csv formátumba történnek és ezen a helyen érhetőek el: /home/pi/Documents/weather_station.csv

**Hibaelhárítás**

Ha az állomás nem kapcsol be, kérjük ellenőrizze az áramellátáshoz szükséges tápkábel csatlakozását, valamint azt, hogy LCD kijelző a szükséges HDMI és USB kábellel a helyén van-e.
Ha az alkalmazás nem indulna el, kérjük ellenőrizze, hogy az "Idojaras_allomas.py" nevű állomány elérhető-e az alábbi elérésen: /home/pi/Documents/
Manuális indításra a `sudo python /home/pi/Documents/Idojaras_allomas.py` paranccsal van lehetőség terminalon keresztül.
/home/pi/Documents/ mappában kell lennie az alkalmazás logojának is images.gif néven.
Ha a felhasználói felületen a "Nem erkezett adat a szenzortol!" üzenet jelenik meg, kérjük ellenőrizze a szenzor csatlakozását.

**Hibabejelentés**

A program használata közben tapasztalt hibákat az alábbi címen jelentheti be: vargatom84 kukac gmail.com

