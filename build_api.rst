.. highlight:: sh

***************
API-Generierung
***************

APIs generieren
---------------

::

    curl -X GET "https://localhost/aaas/projects/{id}/build" ...

Datenbank migrieren
-------------------

::

    curl -X GET "https://localhost/aaas/system/migrate" ...

Applikationscache leeren
------------------------

::

    curl -X GET "https://localhost/aaas/system/clear-cache" ...