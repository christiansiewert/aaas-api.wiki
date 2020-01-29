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
