## Primera part: Web Scraping

_Runtime:_ **Python**

El primer bloc de codi treballa abm una llista de URLs, la qual s'ha de modificar manualment. Un cop tenim la llista d'URLs, en iniciar el codi se'ns sol·licitarà introduir el nom del conte. En altres paraules, el nom del conte servirà per a rastrejar el text i dades al llarg de tot el procés de recopilació de dades. No cal que sigui el nom del conte, pot ser qualsevol altre codi que a l'usuari li serveixi per a identificar les dades.

El nom dels fitxers ja no contindrà el nom del conte. Sinó l'idioma del conté, el qual s'extreu a partir dels URLs. Al domini grimmstories.com, l'idioma s'indica sempre entre barres i en sistem ISO639. Per exemple, /en/ per anglès. Si es volen extreure dades d'un altre domini, potser caldrà modificar l'expressió regular al codi. 

La carpeta resultant tindrà el nom que l'usuari ha introduit a l'input i contindrà els següents materials:

1. Un document .txt per a cada web amb tots els seus continguts corresponents al directori principal anomenat *idioma*_Conte_Sencer
2. Una carpeta per URL al directori principal anomenada *idioma*_paràgrafs. 
3. Cada carpeta contindrà tants fitxers .txt com paràgrafs tingui el contingut de l'URL, els quals estaràn numerats.
