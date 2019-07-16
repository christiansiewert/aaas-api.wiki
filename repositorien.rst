.. highlight:: sh

************
Repositorien
************

Wenn Sie das Kapitel *Projekte* gelesen haben, dann haben Sie eventuell schon eine gewisse Vorstellung davon, wie Sie Repositorien anlegen können. So, wie bei Projekten auch, reicht dafür derzeit ebenfalls lediglich ein *Name* und ein optionaler *Beschreibungstext*.

Repositorien anlegen
--------------------

Um ein Repositorium anlegen zu können, senden Sie, wie oben bereits erwähnt, einen Namen und einen optionalen Beschreibungstext. Sie müssen bei einem Repositorium zusätzlich das Projekt angeben, welches Sie dem Repositorium zuordnen möchten. Sie können dafür entweder eine dereferenzierbare IRI angeben oder Sie benutzen Serialisierungsgruppen und fügen das Projekt als eingebette Ressource hinzu.

.. Hint:: Serialisierungsgruppen für den Denormalisierungs-Kontext sind derzeit noch nicht implementiert.

Wenn Sie das ``project``-Attribut weglassen, antwortet der API-Server mit einer entsprechenden Fehlermeldung:

.. code-block:: JSON

    {
        "type": "https://tools.ietf.org/html/rfc2616#section-10",
        "title": "An error occurred",
        "detail": "project: This value should not be blank.",
        "violations": [
            {
                "propertyPath": "project",
                "message": "This value should not be blank."
            }
        ]
    }

Wir legen ein Repositorium über eine dereferenzierbare IRI an::

    curl -X POST "https://localhost/aaas/project_repositories" ...

.. code-block:: JSON

    {
      "name": "Blog",
      "description": "Blog repository holds services for our blog.",
      "project" : "/aaas/projects/1"
    }

Der API-Server antwortet mit dem angelegten Repositorium:

.. code-block:: JSON

    {
        "id": 3,
        "name": "Blog",
        "description": "Blog repository holds services for our blog.",
        "project": "/aaas/projects/1",
        "services": [
        ]
    }

Repositorien bearbeiten
-----------------------

Beim Bearbeiten eines Repositoriums gehen Sie gleichermaßen vor, wie beim Bearbeiten eines API-Projekte. Es ändert sich lediglich der API-Endpunkt::

    curl -X PUT "https://localhost/aaas/project_repositories/1" ...

.. code-block:: JSON

    {
        "name": "Edited Shop",
        "description": "I edited this shop."
    }

.. code-block:: JSON

    {
        "id": 1,
        "name": "Edited Shop",
        "description": "I edited this shop.",
        "project": "/aaas/projects/2",
        "services": [
        ]
    }

Repositorien anzeigen
---------------------

Um sich alle Repositorien anzeigen zu lassen, die einem API-Projekt zugeordnet sind, verwenden Sie einen entsprechenden Query-Parameter und übergeben den eineindeutigen Schlüssel des entsprechenden Projekts::

    curl -X GET "https://localhost/aaas/project_repositories?project=2" ...

.. code-block:: JSON

    [
        {
            "id": 2,
            "name": "My blog",
            "description": "Repository for my blog",
            "project": "/aaas/projects/2/build",
            "services": [
            ]
        },
        {
            "id": 3,
            "name": "My online shop",
            "description": "Repository for my online shop",
            "project": "/aaas/projects/2/build",
            "services": [
            ]
        }
    ]


Repositorien löschen
--------------------

Sie senden einen HTTP-DELETE-Request an den entsprechenden API-Endpoint::

    curl -X DELETE "https://localhost/aaas/project_repositories/1" ...

Das Repositorium wird gelöscht, wenn es sich in Ihrer Datenbank befindet.