.. highlight:: sh

*************
Servicefilter
*************

Mit den von uns zur Verfügung gestellten Servicefiltern können Sie Ihre API-Konsumenten in die Lage versetzen, Antwort-Kollektionen Ihrer API nach bestimmten Kriterien zu filtern. Bei einem Autoren-Service wäre es so beispielsweise möglich, sich alle Autoren ausgeben zu lassen, die mit Vornamen ``Marcel`` heißen.

Filtertypen
-----------

Wir implementieren eine ganze Reihe an verschiedenen Filtertypen:

+--------------+---------------------------------------------------------------------------------------------+
|    **Typ**   |                **Definition**                                                               |
+--------------+---------------------------------------------------------------------------------------------+
| string       | Ermöglicht das Filtern nach Zeichenketten.                                                  |
+--------------+---------------------------------------------------------------------------------------------+
| date         | Ermöglicht das Filtern nach Datumsformaten.                                                 |
+--------------+---------------------------------------------------------------------------------------------+
| boolean      | Ermöglicht das Filtern nach ``true``- und ``false``-Werten                                  |
+--------------+---------------------------------------------------------------------------------------------+
| numeric      | Ermöglicht das Filtern nach numerischen Angaben.                                            |
+--------------+---------------------------------------------------------------------------------------------+
| range        | Ermöglicht das Filtern nach Wertebereichen.                                                 |
+--------------+---------------------------------------------------------------------------------------------+
| exists       | Ermöglicht das Filtern nach ungleich ``null``-Werten.                                       |
+--------------+---------------------------------------------------------------------------------------------+
| order        | Ermöglicht auf- und absteigende Sortierung nach entsprechenden Kriterien.                   |
+--------------+---------------------------------------------------------------------------------------------+

Anlegen von Servicefiltern
--------------------------

Wenn Sie einen Servicefilter anlegen möchten, dann spezifizieren Sie den entsprechenden Filtertyp und geben eine Reihe an Servicefeldern (Filtereigenschaften) an, nach denen gefiltert werden soll. Wir geben Ihnen im Folgenden je Filter ein Beispiel zur Erstellung und ein Beispiel zur späteren Verwendung.

.. Hint:: Beachten Sie bitte, dass wir die Filtereigenschaften datenbanktechnisch von den jeweiligen Filtern separiert haben. Der einfachheitshalber benutzen wir daher in den folgenden Beispielen die ``filterProperty``-Serialisierungsgruppe und sparen uns damit das Absetzen eines zusätzlichen HTTP-Requests.

Stringfilter
^^^^^^^^^^^^

Der Stringfilter ermöglicht das Filtern nach bestimmten Zeichenketten. Die zu filternden Zeichenketten können Sie dabei auf unterschiedliche Art und Weise definieren. Man spricht dabei von sog. *Matching Strategies*.

+--------------------+---------------------------------------------------------------------------------------+
|    **Strategie**   |                **Definition**                                                         |
+--------------------+---------------------------------------------------------------------------------------+
| exact              | Der Feldwert muss exakt mit der Zeichenkette übereinstimmen. ``LIKE text``            |
+--------------------+---------------------------------------------------------------------------------------+
| partial            | Im Feldwert muss die Zeichenkette vorkommen. ``LIKE %text%``                          |
+--------------------+---------------------------------------------------------------------------------------+
| start              | Der Feldwert startet mit der Zeichenkette. ``LIKE text%``                             |
+--------------------+---------------------------------------------------------------------------------------+
| end                | Der Feldwert endet mit der Zeichenkette. ``LIKE %text``                               |
+--------------------+---------------------------------------------------------------------------------------+
| word_start         | Sucht nach Wörtern, die mit der Zeichenkette beginnen. ``LIKE text% OR LIKE % text%`` |
+--------------------+---------------------------------------------------------------------------------------+

Sie senden einen HTTP-POST-Request an den entsprechenden Endpunkt::

    curl -X POST "https://localhost/aaas/service/filters?groups[]=filterProperty" ...

.. code-block:: JSON

    {
      "type": "string",
      "service": "/aaas/repository/services/3",
      "properties": [
        {
          "field": "/aaas/service/fields/1",
          "value": "start"
        }
      ]
    }

Im obigen Beispiel legen wir einen ``String``-Filter für den entsprechenden Service an und belegen dabei ein Feld mit der ``start``-Match-Strategie.

[BEISPIEL]

Datefilter
^^^^^^^^^^

Der Datefilter erlaubt das Filtern nach Datumsformaten. Wenn Sie ein Servicefeld vom Datentyp ``date``, ``time`` oder ``datetime`` definiert haben, dann können Sie mithilfe des Datefilters beispielsweise alle Datensätze abfragen, deren Feldwert nach oder vor einem bestimmten Datum liegt. Selbstverständlich können Abfragen auch kombiniert werden.

Beim Abfragen können Sie später folgende HTTP-Query-Parameter setzen:

+--------------------+---------------------------------------------------------------------------------------+
|    **Parameter**   |                **Definition**                                                         |
+--------------------+---------------------------------------------------------------------------------------+
| after              | Feldwert liegt nach dem Datum (Inkl. Datum). ``?field.name[after]=date``              |
+--------------------+---------------------------------------------------------------------------------------+
| before             | Feldwert liegt vor dem Datum (Inkl. Datum). ``?field.name[before]=date``              |
+--------------------+---------------------------------------------------------------------------------------+
| strictly_after     | Feldwert liegt nach dem Datum (Exkl. Datum). ``?field.name[strictly_after]=date``     |
+--------------------+---------------------------------------------------------------------------------------+
| strictly_before    | Feldwert liegt vor dem Datum (Exkl. Datum). ``?field.name[strictly_before]=date``     |
+--------------------+---------------------------------------------------------------------------------------+

Wenn das Servicefeld ``null`` beinhalten kann, dann können Sie entsprechende Datensätze inkludieren oder exkludieren. Setzen Sie dafür beim Anlegen der entsprechenden ``filterProperty`` den Wert für ``value`` einfach auf einen der folgenden Werte:

+-------------------------------+----------------------------------------------------------------------------+
|    **Value**                  |                **Definition**                                              |
+-------------------------------+----------------------------------------------------------------------------+
| exclude_null                  | ``null``-Werte werden exkludiert.                                          |
+-------------------------------+----------------------------------------------------------------------------+
| include_null_before           | Betrachtet Datensätze als Älteste.                                         |
+-------------------------------+----------------------------------------------------------------------------+
| include_null_after            | Betrachtet Datensätze als Jüngste.                                         |
+-------------------------------+----------------------------------------------------------------------------+
| include_null_before_and_after | ``null``-Werte werden inkludiert.                                          |
+-------------------------------+----------------------------------------------------------------------------+

Sie senden einen HTTP-POST-Request an den entsprechenden Endpunkt::

    curl -X POST "https://localhost/aaas/service/filters?groups[]=filterProperty" ...

.. code-block:: JSON

    {
      "type": "date",
      "service": "/aaas/repository/services/3",
      "properties": [
        {
          "field": "/aaas/service/fields/4"
        }
      ]
    }

[BEISPIEL]

Booleanfilter
^^^^^^^^^^^^^

Der Booleanfilter ermöglicht das Filtern nach ``true``- oder ``false``-Werten. Wenn Sie ein Servicefeld vom Typ ``boolean`` definiert haben, dann können Sie später alle Datensätze abfragen, für die der entsprechende Feldwert auf ``true`` oder ``false`` gesetzt ist::

    curl -X POST "https://localhost/aaas/service/filters?groups[]=filterProperty" ...

.. code-block:: JSON

    {
      "type": "boolean",
      "service": "/aaas/repository/services/3",
      "properties": [
        {
          "field": "/aaas/service/fields/3"
        }
      ]
    }

[BEISPIEL]

Numericfilter
^^^^^^^^^^^^^

Der Numericfilter ermöglicht das Filtern nach Werten auf numerischen Feldern::

    curl -X POST "https://localhost/aaas/service/filters?groups[]=filterProperty" ...

.. code-block:: JSON

    {
      "type": "numeric",
      "service": "/aaas/repository/services/3",
      "properties": [
        {
          "field": "/aaas/service/fields/2"
        }
      ]
    }

[BEISPIEL]

Rangefilter
^^^^^^^^^^^

Der Rangefilter ermöglicht das Filtern nach Wertebereichen auf numerischen Feldern. Wenn Sie in einem Servicefeld beispielsweise einen Produktpreis persistieren, dann können Sie mithilfe des Rangefilters alle Produkte abfragen, deren Preis in einem bestimmten Bereich liegt.

Bei der späteren Verwendung können Sie einen der folgenden Parameter setzen. Sie können Parameter auch kombinieren.

+--------------------+---------------------------------------------------------------------------------------+
|    **Parameter**   |                **Definition**                                                         |
+--------------------+---------------------------------------------------------------------------------------+
| lt                 | Feldwert ist kleiner als Wert. ``?field.name[lt]=value``                              |
+--------------------+---------------------------------------------------------------------------------------+
| gt                 | Feldwert ist größer als Wert. ``?field.name[gt]=value``                               |
+--------------------+---------------------------------------------------------------------------------------+
| lte                | Feldwert ist kleiner gleich Wert. ``?field.name[lte]=value``                          |
+--------------------+---------------------------------------------------------------------------------------+
| gte                | Feldwert ist größer gleich Wert. ``?field.name[gte]=value``                           |
+--------------------+---------------------------------------------------------------------------------------+
| between            | Feldwert liegt im Wertebereich. ``?field.name[between]=value1..value2``               |
+--------------------+---------------------------------------------------------------------------------------+

Sie senden einen HTTP-Post-Request an den entsprechenden Endpunkt::

    curl -X POST "https://localhost/aaas/service/filters?groups[]=filterProperty" ...

.. code-block:: JSON

    {
      "type": "range",
      "service": "/aaas/repository/services/3",
      "properties": [
        {
          "field": "/aaas/service/fields/2"
        }
      ]
    }

[BEISPIEL]

Existsfilter
^^^^^^^^^^^^

Der Existsfilter filtert eine Kollektion nach annullierbaren Feldern. Wenn einer Ihrer Services beispielsweise ein ``transportFees``-Feld (Transportgebühren) implementiert, bei welchem ``isNullable`` auf ``true`` gesetzt ist, dann können Sie sich später mithilfe des Existsfilter alle Produkte ausgeben lassen, bei denen das entsprechende Feld auf ungleich ``null`` gesetzt ist.

Die Syntax bei der späteren Verwendung unterscheidet sich ein wenig von den vorangegangen Beispielen:

+--------------------+---------------------------------------------------------------------------------------+
|    **Parameter**   |                **Definition**                                                         |
+--------------------+---------------------------------------------------------------------------------------+
| exists             | Sie übergeben noch den Feldnamen: ``?exists[field.name]=<true|false|1|0>``            |
+--------------------+---------------------------------------------------------------------------------------+

Sie senden einen HTTP-Post-Request an den entsprechenden Endpunkt::

    curl -X POST "https://localhost/aaas/service/filters?groups[]=filterProperty" ...

.. code-block:: JSON

    {
      "type": "exists",
      "service": "/aaas/repository/services/3",
      "properties": [
        {
          "field": "/aaas/service/fields/5"
        }
      ]
    }

[BEISPIEL]

Orderfilter
^^^^^^^^^^^

Der Orderfilter ermöglicht das feldbasierte auf- und absteigende Sortieren Ihrer API-Kollektionen. Bei der späteren Verwendung müssen Sie, wenn Sie keinen Standard definiert haben, die Sortierreihenfolge angeben::

+--------------------+---------------------------------------------------------------------------------------+
|    **Parameter**   |                **Definition**                                                         |
+--------------------+---------------------------------------------------------------------------------------+
| asc                | Sortiert aufsteigend. ``?order[field.name]=asc``                                      |
+--------------------+---------------------------------------------------------------------------------------+
| desc               | Sortiert absteigend. ``?order[field.name]=desc``                                      |
+--------------------+---------------------------------------------------------------------------------------+

Sie können auch eine Standard-Sortierreihenfolge festlegen, indem Sie als Wert für ``value`` entweder ``ASC`` oder ``DESC`` festlegen::

    curl -X POST "https://localhost/aaas/service/filters?groups[]=filterProperty" ...

.. code-block:: JSON

    {
      "type": "order",
      "service": "/aaas/repository/services/3",
      "properties": [
        {
          "field": "/aaas/service/fields/1",
          "value": "ASC"
        }
      ]
    }

Beachten Sie bitte, dass wir im Request oben ``value`` auf ``ASC`` gesetzt haben. ``?order[field]`` sortiert später also automatisch aufsteigend und erwartet dementsprechend keinen Wert für den Parameter.

[BEISPIEL]
