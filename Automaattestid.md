_*Esitasime hiljem, sest "raporti" saab iga kord peale testi jooksutamist. Siia siis lihtsalt kiire selgitus ja ka testi tulemuse pilt._

Automaattestid tegime **Selenium IDE**-ga. Testi jaotasime kolmeks osaks, et oleks võimalik erinevaid asju rakenduses kontrollida ilma, et peaks kogu testi jooksutama. Test kontrollib peale käske, kas ka reaalselt on vastav sündmus toimunud. Testi tingimuseks on, et kasutaja on juba hääle andnud ja kasutaja registreeritud, sest siis saame kasutada samu teste korduvalt ilma probleemideta - st. "kasutaja on juba registreeritud"/"Hääl muudetud" näitab, et rakendus töötab korrektselt (andmebaasiga suhtlus toimub õigesti). Alustada index.php'l välja logituna, niimoodi ka test lõppeb. <br>

Testi esimene osa kontrollib **üldist tööd** (kõik lehed, login/logout).<br>
Testi teine osa kontrollib kõikide lehtede **meldimise** (peale login-i jääd/viib soovitud lehele)<br>
Testi kolmas osa kontrollib **registreerimise toimimist**.<br>

_Automaattesti tulemus_
![Automaattest](http://oi60.tinypic.com/11qsrp5.jpg)

**[[Githubis testi kood|https://github.com/riiwo/Veebirakendused2015/tree/master/Automaattestid]]**