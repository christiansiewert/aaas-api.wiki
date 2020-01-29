.. highlight:: sh

************************
Generisches Baumdiagramm
************************

Mit einem durch AaaS-API erstellten generischen Baumdiagramm können Sie Stamm- oder Entscheidungsbäume in Ihrer Datenbank abbilden oder andere allgemeingültige Baumstrukturen entwerfen und implementieren.

Sie müssen dafür lediglich einen Service vom Typ ``tree`` erzeugen. Die von AaaS-API zur Verfügung gestellten Schnittstellen zum Umgang mit der dann generierten Baumstruktur sind einheitlich.

Tree-Service anlegen
--------------------

Wir erzeugen ein Projekt samt Repositorium und einen Service vom Typ ``tree``::

    curl -X POST "https://localhost/aaas/projects?groups[]=project&groups[]=repository&groups[]=service&groups[]=field" ...

.. code-block:: JSON

    {
        "name":"My API Project",
        "repositories":[
            {
                "name":"Examples",
                "services":[
                    {
                        "name":"Family",
                        "type":"tree",
                        "fields":[
                            {
                                "name":"name",
                                "dataType":"string",
                                "length":255
                            },
                            {
                                "name":"birthdate",
                                "dataType":"date"
                            }
                        ]
                    }
                ]
            }
        ]
    }

Der API-Server antwortet mit dem HTTP-Statuscode 201 und der eben gerade erzeugten Ressource:

.. code-block:: JSON

    {
        "id": 1,
        "name": "My API Project",
        "description": null,
        "repositories": [
            {
                "id": 1,
                "name": "Examples",
                "description": null,
                "services": [
                    {
                        "id": 1,
                        "name": "Family",
                        "description": null,
                        "type": "tree",
                        "fields": [
                            {
                                "id": 1,
                                "name": "name",
                                "description": null,
                                "dataType": "string",
                                "length": 255,
                                "dataTypePrecision": null,
                                "dataTypeScale": null,
                                "isUnique": false,
                                "isNullable": false,
                                "options": [
                                ],
                                "constraints": [
                                ],
                                "relation": null
                            },
                            {
                                "id": 2,
                                "name": "birthdate",
                                "description": null,
                                "dataType": "date",
                                "length": null,
                                "dataTypePrecision": null,
                                "dataTypeScale": null,
                                "isUnique": false,
                                "isNullable": false,
                                "options": [
                                ],
                                "constraints": [
                                ],
                                "relation": null
                            }
                        ]
                    }
                ]
            }
        ]
    }

Migration des Systems
---------------------

Wir erstellen nun aus dem angelegten Projekt eine PHP-API, migrieren die Datenbank und leeren den Applikationscache unserer Anwendung::

    curl -X GET "https://localhost/aaas/projects/1/build"
    curl -X GET "https://localhost/aaas/system/migrate"
    curl -X GET "https://localhost/aaas/system/clear-cache"

Die von AaaS-API erstellte PHP-API können wir dann sofort nutzen.

.. image:: images/family.png

Anlegen von Knoten
------------------

Sie können die API benutzen, um Ihre Baumstruktur zu befüllen::

    curl -X POST "https://localhost/api/examples/families"

.. code-block:: JSON

    {
      "name" : "Leon Huber",
      "birthdate" : "2002-05-08"
    }

Der API-Server antwortet dann mit der erstellten Ressource::

    code-block:: JSON

    {
        "id": 1,
        "parent": null,
        "children": [
        ],
        "name": "Leon Huber",
        "birthdate": "2002-05-08T00:00:00+02:00"
    }

Sie können dann Vorfahren von ``Leon Huber`` anlegen::

    curl -X POST "https://localhost/api/examples/families"

.. code-block:: JSON

    {
      "name" : "Sara Huber",
      "birthdate" : "1987-04-15",
      "parent" : "/api/examples/families/1"
    }

    {
      "name" : "Erik Huber",
      "birthdate" : "1982-09-14",
      "parent" : "/api/examples/families/1"
    }

Wir erstellen noch die Eltern von ``Sara Huber``::

    curl -X POST "https://localhost/api/examples/families"

.. code-block:: JSON

    {
      "name" : "Michelle Huber",
      "birthdate" : "1957-01-10",
      "parent" : "/api/examples/families/2"
    }

    {
      "name" : "Marcel Huber",
      "birthdate" : "1960-03-17",
      "parent" : "/api/examples/families/2"
    }
