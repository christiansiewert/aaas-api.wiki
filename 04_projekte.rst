.. highlight:: sh

********
Projekte
********

Wenn Sie den Abschnitt *Einführung* gelesen haben, dann wissen Sie, dass Sie Ihre Datenmodelle in Form von Repositorien modularisieren können. Eine Anzahl an Repositorien widerum bildet Ihr API-Projekt ab. Mit *AaaS-API* können Sie mehrere API-Projekte anlegen. Dafür reicht derzeit ein *Name* und ein optionaler *Beschreibungstext*.

.. Hint:: In allen folgenden Beispielen lassen wir den Header- und Request-Body-Parameter weg. In den Beispielen setzen wir voraus, dass Sie in allen HTTP-Requests den HTTP-Header ``Content-Type``  und ``Accept`` auf ``application/json`` setzen. Zur besseren Lesbarkeit fügen wir JSON-Code-Blöcke ein.

Ein API-Projekt anlegen
-----------------------

Sie senden einen HTTP-POST-Request an den entsprechenden Endpoint und schicken valides JSON im HTTP-Request-Body::

    curl -X POST "https://localhost/aaas/projects" -H HTTP_REQUEST_HEADER -d HTTP_REQUEST_BODY

Für obiges Beispiel könnte Ihr HTTP-Request wie folgt aussehen::

.. code-block:: JSON

    {
      "name": "My API",
      "description": "This is my API project."
    }

Wenn Sie keinen Beschreibungstext angeben möchten, können Sie ihn entweder auf ``null`` setzen oder Sie lassen das entsprechende Attribut weg::

.. code-block:: JSON

    {
      "name": "My API",
      "description": null
    }

.. code-block:: JSON

    {
      "name": "My API"
    }

Der API-Server antwortet dann mit dem erstellten Datensatz::

.. code-block:: JSON

    {
        "id": 12,
        "name": "My API",
        "description": "This is my API project.",
        "repositories": [
        ]
    }
