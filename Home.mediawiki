Documentació de la API

La API ens permet cercar uns índex dels diferents campions de League Of Legends.

Crides:
* /api/posicion : Posició de tots els campions
* /api/region : llista de les regions als que perteneixen els campions
* /api/precio : llista dels preus per campions
* /api/champ : llista de tots els campions
* /api/year : llista dels anys en el que hi ha sortit cada campio
== API en producció ==
Podeu provar aquesta API en producció a
    http://infinity-world.tk

Per exemple:
    curl http://infinity-world.tk/api/posicion

== /api/posicion ==
{| class="wikitable"
!colspan="3"|Request
|-
!colspan="3"|GET /api/posicion
|-
!Param
!Values
!Description
|-
| 
| 
| no hi ha paràmetres
|}

Aquesta response retorna les dades en format '''JSON''', però podria tenir altres formats (XML, plain text):
{| class="wikitable"
!colspan="3"|Response : JSON
|-
!colspan="3"|GET /api/barris
|-
!Param
!Values
!Description
|-
|
| Array JSON [ ]
| Registres de dades:<br>
{<br>
"barri": string,<br>
"districte": int,<br>
}
|}

<br>

== /api/barri/{cadena} ==

Podem fer cerca de barris per cadena (en el nom del barri):

{| class="wikitable"
!colspan="3"|Request
|-
!colspan="3"|GET /api/barri/{cadena_de_cerca}
|-
!Param
!Values
!Description
|-
| cadena_de_cerca
| string
| Cadena de caràcters per la que buscar en els noms dels barris.
|}

Aquesta response retorna les dades en format '''JSON''', però podria tenir altres formats (XML, plain text):
{| class="wikitable"
!colspan="3"|Response : JSON
|-
!colspan="3"|GET /api/barri/{cadena_de_cerca}
|-
!Param
!Values
!Description
|-
|
| Array JSON [ ]
| Registres de dades:<br>
{<br>
"barri": string,<br>
"districte": int,<br>
"any": int,<br>
"semestre": enum(1,2),<br>
"preu": float<br>
}
|}

Per exemple, per buscar les dades del barri de la Barceloneta, podriem cercar pel string "barcelon":
 $ curl localhost:8000/api/barri/barcelon
 [{"barri":"3. la Barceloneta","districte":"1","any":"2012","semestre":"1","preu":"118,6"},{"barri":"3. la Barceloneta","districte":"1","any":"2011","semestre":"2","preu":"118,2"},{"barri":"3. la Barceloneta","districte":"1","any":"2011","semestre":"1","preu":"118,5"},{"barri":"3. la Barceloneta","districte":"1","any":"2010","semestre":"2","preu":"119,7"},{"barri":"3. la Barceloneta","districte":"1","any":"2010","semestre":"1","preu":"115,5"},{"barri":"3. la Barceloneta","districte":"1","any":"2009","semestre":"2","preu":"113,9"},{"barri":"3. la Barceloneta","districte":"1","any":"2009","semestre":"1","preu":"120,7"},{"barri":"3. la Barceloneta","districte":"1","any":"2008","semestre":"2","preu":"120,3"},{"barri":"3. la Barceloneta","districte":"1","any":"2008","semestre":"1","preu":"114.0"},{"barri":"3. la Barceloneta","districte":"1","any":"2007","semestre":"2","preu":"119,2"},{"barri":"3. la Barceloneta","districte":"1","any":"2007","semestre":"1","preu":"119,1"}]

<br>

== /api/idbarri/<id> ==

Aquesta ens permet accedir a les dades per barris però en un format JSON diferent:

{| class="wikitable"
!colspan="3"|Request
|-
!colspan="3"|GET /api/idbarri/{id_barri}
|-
!Param
!Values
!Description
|-
| cadena_de_cerca
| string
| Cadena de caràcters per la que buscar en els noms dels barris.
|}

Aquesta response retorna les dades en format '''JSON''', però podria tenir altres formats (XML, plain text):
{| class="wikitable"
!colspan="3"|Response : JSON
|-
!colspan="3"|GET /api/idbarri/{id_barri}
|-
!Param
!Values
!Description
|-
| status
| "OK" / "ERROR"
| Estat intern de la consulta/acció
|-
| barri
| string
| Nom del barri
|-
| barri_id
| integer
| ID del barri consultat
|-
| districte
| integer
| ID del districte del barri consultat
|-
| preus
| Array JSON [ ]
| Registres de dades { "any":int, "semestre": int, "preu": float }
|-
| missatge
| string
| Detalls sobre el possible error en la consulta
|}