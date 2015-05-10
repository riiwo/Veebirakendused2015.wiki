1) Kasutame AJAXi XML ja XSLT kombinatsiooni hääletuslehel **election.php** lisaväljade toomiseks. Antud lehel on kaks <select> tag'i (valimised ja ringkond), mis 'onchange=""' korral pöörduvad AJAX funktiooni kasutades andmebaasipoole ning luuakse uus <select> tag (kandidaat) ja hääletusnupp. Kandidaatide <select>'i kuvatakse kõik kandidaadid, kelle poolt hääletada saab. Tänu sellele ei pea lehte uuesti laadima ega ka lehelt lahkuma uute andmete saamiseks.  </br>

2) Hääletamisnupp töötab antud lehel samamoodi AJAXit kasutades. Ka seal ei lahkuta lehelt ja kuvatakse kas hääl anti,muudeti või tegevus nurjus. Samuti teeb see raskemaks võltsimise.</br>

3) Kasutame AJAX XML ja XSLT kombinatsiooni (2) sarnaselt veel ka setcandidate.php lehel, millega lisatakse kandidatuur mingile kindlale valimisele mingis kindlas ringkonnas ja mingis kindlas erakonnas.

4) AJAX-it jQuery kujul kasutamise kasutaja registreerimisel, et saaks lehte uuendamata kontrollida sisestatud väljade korrektsust. 

5) Hääletuslehel, **election.php**, saab ka kasutada **bookmark**'i, salvestatakse tehtud valikud.