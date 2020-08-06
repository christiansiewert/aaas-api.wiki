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
| string       | Ermöglicht das Filter nach Zeichenketten.                                                   |
+--------------+---------------------------------------------------------------------------------------------+
| date         | Ermöglicht das Filter nach Datumsformaten.                                                  |
+--------------+---------------------------------------------------------------------------------------------+
| boolean      | Ermöglicht das Filter nach ``true``- und ``false``-Werten                                   |
+--------------+---------------------------------------------------------------------------------------------+
| numeric      | Ermöglicht das Filter nach numerischen Angaben.                                             |
+--------------+---------------------------------------------------------------------------------------------+
| range        | Ermöglicht das Filter nach Wertebereichen.                                                  |
+--------------+---------------------------------------------------------------------------------------------+
| exists       | Ermöglicht das Filter nach ungleich ``null``-Werten.                                        |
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


