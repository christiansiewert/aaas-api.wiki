.. highlight:: sh

***********
Paginierung
***********

Mithilfe der ``itemsPerPage``- und ``page``-Parameter können Sie API-Kollektionen paginieren und sich auf diese Art durch Ihre Datensätze bewegen. Die maximale Anzahl an Datensätzen pro Seite ist auf 100 festgelegt. Wenn Sie einen größeren Wert benötigen, dann bearbeiten Sie bitte die entsprechende Konfigurationsvariable in `api_platform.yaml`_.

+--------------------+---------------------------------------------------------------------------------------+
|    **Strategie**   |                **Definition**                                                         |
+--------------------+---------------------------------------------------------------------------------------+
| page               | Der Feldwert muss exakt mit der Zeichenkette übereinstimmen. ``LIKE text``            |
+--------------------+---------------------------------------------------------------------------------------+
| itemsPerPage       | Im Feldwert muss die Zeichenkette vorkommen. ``LIKE %text%``                          |
+--------------------+---------------------------------------------------------------------------------------+

Beispiel
--------

Sie setzen die entsprechenden HTTP-Query-Parameter::

    curl -X POST "https://localhost/api/blog/articles?itemsPerPage=2" ...

.. code-block:: JSON

    [
        {
            "id": 1,
            "title": "Article 1"
        },
        {
            "id": 2,
            "title": "Article 2"
        }
    ]

Mit ``page``-Parameter::

    curl -X POST "https://localhost/api/blog/articles?itemsPerPage=2&page=2" ...

.. code-block:: JSON

    [
        {
            "id": 3,
            "title": "Article 3"
        },
        {
            "id": 4,
            "title": "Article 4"
        }
    ]

Nächste Seite::

    curl -X POST "https://localhost/api/blog/articles?itemsPerPage=2&page=3" ...

.. code-block:: JSON

    [
        {
            "id": 5,
            "title": "Article 5"
        },
        {
            "id": 6,
            "title": "Article 6"
        }
    ]

.. _api_platform.yaml: https://github.com/christiansiewert/aaas-api/blob/master/config/packages/api_platform.yaml#L20
