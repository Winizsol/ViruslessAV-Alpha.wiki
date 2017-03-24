# Aláírások telepítése a Virusless AntiVirus Alpha szoftverhez
Az itt megtalálható Virusless AntiVirus példányhoz nem járnak aláírások, ezért mindenki aki innen szerzi be a szoftvert, annak magának kell telepítenie az aláírásokat.
### A telepítés folyamata
1. Nyissa meg a Virusless AntiVirus telepítési mappáját
2. Navigáljon a `bin/Debug` mappába!
3. Hozzon létre egy `md5.txt` fájlt!
4. Írja oda be az érzékelendő fájlok MD5 hash-ét! (egy hash/sor)
5. Mentse el a fájlt!
### Tesztelés
1. Nyissa meg az `md5.txt` fájlt!
2. Illessze be a `15bfc9bf82dd7d8dcac7478ada26b58a` hash-et az egyik sorba!
3. Scan-elje a `demo/detection.vav` fájlt!
4. Amennyiben minden lépést helyesen csinált, akkor a Virusless AntiVirus a kiválasztott fájlt fertőzőnek fogja érzékelni.