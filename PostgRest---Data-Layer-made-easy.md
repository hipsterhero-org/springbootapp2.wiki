## PostgRest - Data Layer made easy

Descrizione:

Il primo strato che incontriamo nell'architettura a microservizi è il data layer. Questo è il primo insieme di server ha la peculiarità di essere vicino al database.
Per interfacciarci con postgresql abbiamo trovato una soluzione snella e rapida per esporre le tabelle a microservizi.
Questo server si chiama PostgRest ed espone in automatico uno swagger e tutti gli endpoint, categorizzati per tabella.

Non sarà più necessario quindi fare alcun sviluppo nè creare JPA entities e mappature su POJO.

Link utili:

* https://editor.swagger.io/
* https://postgrest.org/en/stable/ecosystem.html#example-apps
* https://github.com/PostgREST/postgrest


**POC:**
https://test-postgrest2.herokuapp.com/
una volta che appare lo swagger in formato json sul browser copiare ed incollarlo sul seguente link:
https://editor.swagger.io/


info: questo endpoint non fa parte di questo repository, per semplicità è stato deployato su un altra app.

**NOTA**
utilizzando postgrest button per heroku è fondamentale utilizzare la versione 7.0.0 e non la 7.0.1





