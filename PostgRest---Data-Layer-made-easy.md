## PostgRest - Data Layer made easy

Descrizione:

Nella nostra architettura a microservizi il primo strato che andiamo a trvoare è il data layer.
Il data layer è il primo server che si trova subito dopo il database.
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





