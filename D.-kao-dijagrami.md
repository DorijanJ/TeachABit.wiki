![](https://github.com/DorijanJ/TeachABit/blob/devdoc/docs/images/dijagram_stanja.png)

Na stranici se mogu odabrati tečajevi, radionice i forumi (nazvat ćemo ih stavkama). Klikom na bilo koji od njih pojavljuje se popis novih stavki (tip ovisan o odabranoj kategoriji). Mi možemo izabrati neku stavku i pregledati kratki opis. Ako se radio o radionicama i tečajevima, mi se možemo pretplatiti na stavku. Pretplata može biti besplatna, ali ne mora (forumima je pristup besplatan). Svaki korisnik može kreirati, uređivati i brisati svoje stavke. I naravno moguća je komentiranje bilo koje stavke.

--------------------------------------------------------------

![](https://github.com/DorijanJ/TeachABit/blob/devdoc/docs/images/dijagram_aktivnosti.png)

Prikazuje tijek podataka u procesu kreacije stavke.


--------------------------------------------------------------

![](https://github.com/DorijanJ/TeachABit/blob/devdoc/docs/images/dijagram_komponenti.png)

Na frontu se koristi react i na frontu se određuje routing na ostale stranice. Front šalje kod (HTML, CSS, JS) korisniku. Preko HTTP također korisnik komunicira s backendom. Nisam previse upoznat s backendom pa sam ovaj dijagram radio uz pomoć M. Jurišića.
(Isto tako imam osjećaj da ovaj prikaži interface treba biti HTTP)


--------------------------------------------------------------

![](https://github.com/DorijanJ/TeachABit/blob/devdoc/docs/images/dijagram_razmjestaja.png)

Korisnik (preglednik) komunicira sa serverom preko HTTP protokola. Server je virtualka koja koristi linux operacijski sustav. Koristimo nginx kako bi exposali port (tako da se može koristiti preko interneta) nginx ima konfiguracijsku datoteku koju pročita tijekom pokretanja (ali je ne koristi dalje). Tamo se samo specificira putanja na react direktorij (npr. index.tsx). Zatim imamo .dll datoteku koja nastaje prilikom buildanja backenda. To je executable koji se pokreće dotnet komandom. I na kraju imamo bazu podataka, baza podataka se kreira također dotnet (to je samo kreiranje tablica, postgreSQL zapravo puni te tablice i sl). 
