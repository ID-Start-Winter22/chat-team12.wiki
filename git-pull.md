git pull -> ist eine Kombination aus:
git fetch -> wird beim pullen durchgeführt, downloaded alle Änderungen des Remote Repository auf den lokalen R
epo
und:
git merge -> git führt sofort einen merge durch, dieser wendet die Änderungen des Remotes auf deinen lokalen e Repository an
Tipp: Man sollte am besten jedes mal bevor man an einer neuen Branch arbeitet / Änderungen vornimmt einen Git Pull durchführen (führt zu weniger / keinen merge - Konflikt(en))