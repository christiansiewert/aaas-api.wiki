.. highlight:: sh

**************
Feldrelationen
**************

Über die von uns zur Verfügung gestellten Feldrelationen können Sie Beziehungen unter Ihren Services abbilden. Wenn Sie eine Anzahl an Produkten persistieren möchten und jedes Produkt ist dabei einer Kategorie zugeordnet, dann macht es Sinn, das Datenmodell für Kategorien vom Datenmodell für Produkte zu separieren. Sie hätten dann sowohl einen Service für Produkte, als auch für Kategorien. Die Verknüpfung der Services untereinander können Sie mit Feldrelationen realisieren.

Relationstypen
--------------

Es existieren vier unterschiedliche Relationstypen:

+--------------+---------------------------------------------+-----------------------------------+
|    **Typ**   |                **Definition**               |           **Beispiel**            |
+--------------+---------------------------------------------+-----------------------------------+
| OneToOne     | Ein Datensatz aus Ihrem Service ist genau   | - Kontaktdaten einer Person       |
|              | einem Datensatz aus einem anderen Service   | - Produktdetails eines Produkts   |
|              | zugeordnet.                                 |                                   |
+--------------+---------------------------------------------+-----------------------------------+
| OneToMany    | Ein Datensatz aus Ihrem Service ist         | - Bestellvorgänge eines Kunden    |
| ManyToOne    | mehreren Datensätzen aus einem anderen      | - Produkte in einer Kategorie     |
|              | Service zugeordnet.                         |                                   |
+--------------+---------------------------------------------+-----------------------------------+
| ManyToMany   | Mehrere Datensätze aus Ihrem Service sind   | - Produkte in mehreren Kategorien |
|              | mehreren Datensätzen aus einem anderen      |                                   |
|              | Service zugeordnet.                         |                                   |
+--------------+---------------------------------------------+-----------------------------------+

.. Hint:: Die Generierung Ihrer API bricht momentan vorzeitig ab, wenn Sie an einer Stelle eine ``OneToMany``-Relation definieren. Wir rüsten die Funktionalität später nach. Wenn Sie eine ``OneToMany``-Beziehung implementieren möchten, dann gehen Sie vorläufig bitte den umgekehrten Weg und implementieren am inversen Service eine ``ManyToOne``-Relation. Die Funktionalität Ihrer API ist später dieselbe.
