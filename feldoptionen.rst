.. highlight:: sh

************
Feldoptionen
************

Sie können Ihren Feldern eine bestimmte Anzahl an Optionen zuordnen. Diese Optionen werden beim Generieren Ihrer Datenbanktabellen den entsprechenden Spalten zugewiesen. Wir implementieren derzeit folgende Optionen:

+--------------+----------------------------------------------------+
| **Option**   | **Beschreibung**                                   |
+--------------+----------------------------------------------------+
| unsigned     | Vorzeichenbehafteter Datentyp. Nur für Ganzzahlen. |
+--------------+----------------------------------------------------+
| default      | Standardwert.                                      |
+--------------+----------------------------------------------------+
| comment      | Spaltenkommentar.                                  |
+--------------+----------------------------------------------------+

Feldoptionen anlegen
--------------------

Beim Anlegen einer Option übergeben Sie den Namen und den Wert der entsprechenden Option::

    curl -X POST "https://localhost/aaas/field/options" ...

.. code-block:: JSON

    {
      "name": "default",
      "value" : "Fancy product",
      "field" : "/aaas/service/fields/6"
    }

Der Server antwortet mit der angelegten Option:

.. code-block:: JSON

    {
        "id": 4,
        "name": "default",
        "value": "Fancy product",
        "field": "/aaas/service/fields/6"
    }

Feldoptionen bearbeiten
-----------------------

Sie senden einen HTTP-PUT-Request an den entsprechenden Endpunkt::

    curl -X PUT "https://localhost/aaas/field/options/4" ...

.. code-block:: JSON

    {
      "value" : "Fancy category"
    }

.. code-block:: JSON

    {
        "id": 4,
        "name": "default",
        "value": "Fancy category",
        "field": "/aaas/service/fields/6"
    }

Feldoptionen löschen
--------------------

Sie senden einen HTTP-DELETE-Request an den entsprechenden Endpunkt::

    curl -X DELETE "https://localhost/aaas/field/options/4"

Der API-Server antwortet mit dem HTTP-Statuscode 204.
