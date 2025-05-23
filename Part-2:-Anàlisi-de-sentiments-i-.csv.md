## Segons part: Anàlisi de Sentiments i .csv

_Runtime:_ **Python**


En aquest bloc de codi, també se li demanarà a l'usuari introduir un input, el qual ha de ser exactament el mateix que ha introduit al primer bloc de codi. En essència, l'input que introdueix ha de ser el nom d'una carpeta la qual contingui fitxers .txt.

Aquest codi entrarà a les subcarpetes *idioma*_paràgrafs i llegirà cada document per a calcular els valors de sentiments de cada fragment. En funció del model d'anàlisi emprat, el nombre màxim de caràcters pot variar, per tant, si es canvia el model, també caldrà canviar aquest valor. 

Finalment, el codi guardarà tots els resultats en dos documents .csv. L'important és el fitxer amb el nom *conte*_dades.csv

1. Un fitxer en el qual els _headers_ de cada columna son els nombres de paràgrafs, les quals contenen els valors de cada llengua; el nom de cada fila.
2. El mateix fitxer .csv, però transposat. Això ens permet fer l'anàlisi. Aquest fitxer te el nom *conte*_dades.csv i és l'important, ja que és el que necessitem per a la tercera part del codi. 
