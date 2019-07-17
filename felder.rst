.. highlight:: sh

******
Felder
******

*Felder* sind Datenattribute, mit denen Sie Ihren Services Eigenschaften zuordnen können. Wenn Sie eine Liste von Produkten persistieren möchten und jedes Produkt hat beispielsweise einen Namen und einen Beschreibungstext, dann legen Sie für diese beiden Datenattribute entsprechende Felder an. Beim Anlegen eines Feldes müssen Sie den entsprechenden Datentyp des Attributes angeben. Bei der Generierung Ihrer Datenbanktabellen wird diese Information weitergereicht, sodass auf Datenbankebene Ihre Tabellenspalten den richtigen Datentypen zugeordnet werden. Wir implementieren derzeit folgende Datentypen:

Datentypen
----------

+--------------+-----------------------------------------------+--------------------------------+
| **Datentyp** | **Beschreibung**                              | **Beispiel**                   |
+--------------+-----------------------------------------------+--------------------------------+
| string       | Variabler Text.                               | Produktname                    |
+--------------+-----------------------------------------------+--------------------------------+
| text         | Sehr lange Zeichenkette.                      | Produktbeschreibung            |
+--------------+-----------------------------------------------+--------------------------------+
| integer      | Ganzzahl.                                     | Produktanzahl im Sortiment     |
+--------------+-----------------------------------------------+--------------------------------+
| decimal      | Gleitkommazahl.                               | Produktpreis                   |
+--------------+-----------------------------------------------+--------------------------------+
| float        | Gleitkommazahl für Berechnungen.              |                                |
+--------------+-----------------------------------------------+--------------------------------+
| boolean      | Boolesche Variable mit zwei möglichen Werten. | Ist Produkt auf Lager?         |
+--------------+-----------------------------------------------+--------------------------------+
| date         | Datum.                                        | Produkthaltbarkeit             |
+--------------+-----------------------------------------------+--------------------------------+
| time         | Uhrzeit.                                      |                                |
+--------------+-----------------------------------------------+--------------------------------+
| datetime     | Datum und Uhrzeit.                            |                                |
+--------------+-----------------------------------------------+--------------------------------+
| relation     | Beziehungen zu anderen Feldern.               | Siehe Kapitel *Feldrelationen* |
+--------------+-----------------------------------------------+--------------------------------+

HTTP-Request-Body
-----------------

Es reicht aus den Namen und Typ des entsprechenden Datenattributes zu spezifizieren, wenn Sie ein Feld anlegen möchten. Je nachdem, welchen Datentyp Sie benutzen möchten, müssen Sie noch weitere Daten im HTTP-Request-Body mitschicken.

+-------------------+---------------------------------------------------+--------------+
| **Schlüssel**     | **Beschreibung**                                  | **Optional** |
+-------------------+---------------------------------------------------+--------------+
| name              | Der Name des Datenattributes.                     | Nein         |
+-------------------+---------------------------------------------------+--------------+
| dataType          | Der Datentyp Ihres Feldes.                        | Nein         |
+-------------------+---------------------------------------------------+--------------+
| description       | Beschreibungstext.                                | Ja           |
+-------------------+---------------------------------------------------+--------------+
| dataTypePrecision | Genauigkeit. Nur für ``decimal``-Typ.             | Ja           |
+-------------------+---------------------------------------------------+--------------+
| dataTypeScale     | Anzahl Nachkommastellen. Nur für ``decimal``-Typ. | Ja           |
+-------------------+---------------------------------------------------+--------------+
| length            | Maximale Länge. Nur für ``string``-Typ.           | Ja           |
+-------------------+---------------------------------------------------+--------------+
| isUnique          | Wert darf in der Spalte nur einmal vorkommen.     | Ja           |
+-------------------+---------------------------------------------------+--------------+
| isNullable        | Wert darf auf ``null`` gesetzt werden.            | Ja           |
+-------------------+---------------------------------------------------+--------------+

Felder anlegen
--------------

Sie schicken valides JSON an den entsprechenden Endpunkt und spezifizieren den dazugehörigen Service::

    curl -X POST "https://localhost/aaas/service/fields" ...

.. code-block:: JSON

    {
      "name" : "color",
      "dataType" : "string",
      "length" : 30,
      "service" : "/aaas/repository/services/1"
    }

Der Server gibt Ihnen das angelegte Feld zurück:

.. code-block:: JSON

    {
        "id": 15,
        "name": "color",
        "description": null,
        "dataType": "string",
        "dataTypePrecision": null,
        "dataTypeScale": null,
        "length": 30,
        "isUnique": false,
        "isNullable": false,
        "service": "/aaas/repository/services/1",
        "options": [
        ],
        "constraints": [
        ],
        "relation": null
    }

 ::

    curl -X POST "https://localhost/aaas/service/fields" ...

.. code-block:: JSON

    {
      "name" : "price",
      "dataType" : "decimal",
      "dataTypePrecision" : 10,
      "dataTypeScale" : 2,
      "service" : "/aaas/repository/services/1"
    }

.. code-block:: JSON

    {
        "id": 17,
        "name": "price",
        "description": null,
        "dataType": "decimal",
        "dataTypePrecision": 10,
        "dataTypeScale": 2,
        "length": null,
        "isUnique": false,
        "isNullable": false,
        "service": "/aaas/repository/services/1",
        "options": [
        ],
        "constraints": [
        ],
        "relation": null
    }

 ::

    curl -X POST "https://localhost/aaas/service/fields" ...

.. code-block:: JSON

    {
      "name" : "email",
      "dataType" : "string",
      "length" : 255,
      "isUnique" : true,
      "service" : "/aaas/repository/services/1"
    }

.. code-block:: JSON

    {
        "id": 18,
        "name": "email",
        "description": null,
        "dataType": "string",
        "dataTypePrecision": null,
        "dataTypeScale": null,
        "length": 255,
        "isUnique": true,
        "isNullable": false,
        "service": "/aaas/repository/services/1",
        "options": [
        ],
        "constraints": [
        ],
        "relation": null
    }

Felder bearbeiten
-----------------

Sie senden die Schlüssel, die Sie bearbeiten möchten an den entsprechenden Endpunkt::

   curl -X PUT "https://localhost/aaas/service/fields/18" ...

.. code-block:: JSON

    {
      "length" : 100
    }

.. code-block:: JSON

    {
        "id": 18,
        "name": "email",
        "description": null,
        "dataType": "string",
        "dataTypePrecision": null,
        "dataTypeScale": null,
        "length": 100,
        "isUnique": true,
        "isNullable": false,
        "service": "/aaas/repository/services/1",
        "options": [
        ],
        "constraints": [
        ],
        "relation": null
    }

Felder löschen
--------------

Sie senden einen HTTP-DELETE-Request an den entsprechenden Endpunkt::

    curl -X DELETE "https://localhost/aaas/service/fields/18"

Wenn das Feld gelöscht wurde, antwortet der API-Server mit dem HTTP-Statuscode 204.
