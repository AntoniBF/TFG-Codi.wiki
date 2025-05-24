En aquesta pàgina explicarem com funcionen els blocs de codi que hem emprat durant l'elaboració del nostre TFG.

El codi consta de 4 parts:

1. _Web Scraping_.
2. Anàlisi de sentiments i estructurar els resultats en fitxers .csv.
3. Representacions gràfiques
4. Càlcul dels coeficients de correlació


## Primera part: _Web Scraping_

_Runtime:_ **Python**

El primer bloc de codi treballa abm una llista de URLs, la qual s'ha de modificar manualment. Un cop tenim la llista d'URLs, en iniciar el codi se'ns sol·licitarà introduir el nom del conte. En altres paraules, el nom del conte servirà per a rastrejar el text i dades al llarg de tot el procés de recopilació de dades. No cal que sigui el nom del conte, pot ser qualsevol altre codi que a l'usuari li serveixi per a identificar les dades.

El nom dels fitxers ja no contindrà el nom del conte. Sinó l'idioma del conté, el qual s'extreu a partir dels URLs. Al domini grimmstories.com, l'idioma s'indica sempre entre barres i en sistem ISO639. Per exemple, /en/ per anglès. Si es volen extreure dades d'un altre domini, potser caldrà modificar l'expressió regular al codi. 

La carpeta resultant tindrà el nom que l'usuari ha introduit a l'input i contindrà els següents materials:

1. Un document .txt per a cada web amb tots els seus continguts corresponents al directori principal anomenat *idioma*_Conte_Sencer
2. Una carpeta per URL al directori principal anomenada *idioma*_paràgrafs. 
3. Cada carpeta contindrà tants fitxers .txt com paràgrafs tingui el contingut de l'URL, els quals estaràn numerats.

## Segona part: Anàlisi de Sentiments i .csv

_Runtime:_ **Python**


En aquest bloc de codi, també se li demanarà a l'usuari introduir un input, el qual ha de ser exactament el mateix que ha introduit al primer bloc de codi. En essència, l'input que introdueix ha de ser el nom d'una carpeta la qual contingui fitxers .txt.

Aquest codi entrarà a les subcarpetes *idioma*_paràgrafs i llegirà cada document per a calcular els valors de sentiments de cada fragment. En funció del model d'anàlisi emprat, el nombre màxim de caràcters pot variar, per tant, si es canvia el model, també caldrà canviar aquest valor. 

Finalment, el codi guardarà tots els resultats en dos documents .csv. L'important és el fitxer amb el nom *conte*_dades.csv

1. Un fitxer en el qual els _headers_ de cada columna son els nombres de paràgrafs, les quals contenen els valors de cada llengua; el nom de cada fila.
2. El mateix fitxer .csv, però transposat. Això ens permet fer l'anàlisi. Aquest fitxer te el nom *conte*_dades.csv i és l'important, ja que és el que necessitem per a la tercera part del codi. 

## Tercera part: Representacions gràfiques

_Runtime:_ **R**

Aquest codi serveix per a fer les representacions gràfiques a partir del .csv creat. En aquest cas, no se'ns demana cap input, però hem de modificar manualment la variable _conte <- "Ventafocs"_ amb el mateix nom de conte o input introduit als blocs de codi anteriors. Això ens serveix per no haver de reescriure les funcions i poder automatitzar al màxim el codi. 

La _string_ introduida a la variable _conte_ també sera al títol de la gràfica per identificar-la: "Valors de sentiments per llengua: _conte_"

Hem creat dues funcions:

1. **plot_sentiments(dades_conte, "DE", "FR", "ES", "EN", glue("Valors de sentiment per llengua: {conte}")))**
>  Crearà la gràfica amb línies que uneixen els punts.
2. **plot_sentiments_regression(dades_conte, "DE", "FR", "ES", "EN", glue("Valors de sentiment per llengua: {conte}")))**
>  Crearà la gràfica sense punts, una línia de regressió per a cada llengua


## Quarta part: Coeficients de correlació

_Runtime_: **R**

Aquest bloc de codi és molt breu. Serveix per a calcular els coeficients de correlació entre totes les llengües. 

Nomes cal modificar una variable ("conte") per a poder-lo executar sobre les dades que ens interessen. 

L'output del codi és un fitxer .csv que inclou el màtrix; el nom del fitxer és *conte*_correlacions.csv.