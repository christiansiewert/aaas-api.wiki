*************
Grundlegendes
*************

Um eine API erstellen zu können, sind eine Reihe von Vorkehrungen notwendig. So muss beispielsweise ein Datenbankentwickler ein entsprechendes Schema konzipieren und bereitstellen und ein Programmierer Schnittstellen entwickeln und implementieren, damit Klienten, Applikationen oder Drittanbieter auf das Datenbanksystem zugreifen können.

Mit *AaaS-API* können Sie programmatisch PHP-APIs generieren und veröffentlichen. Wir stellen Ihnen Schnittstellen zur Verfügung, mit denen Sie sowohl Datenbankschemata entwickeln können als auch entsprechende Programmierschnittstellen für Ihre API-Konsumenten.

Begrifflichkeiten
-----------------

*AaaS-API* bietet die Möglichkeit, ihre *Projekte* in Form von *Repositorien* zu modularisieren. Einem *Repositorium* widerum werden eine Reihe von *Services* (Datenmodelle) zugeordnet, welche ihrerseits Datenbanktabellen aus dem von Ihnen erstellten Schema in Ihrem Datenbanksystem abbilden. Schlussendlich bestehen Services aus Feldern, mit denen Sie Ihren Datenmodellen Eigenschaften zuordnen können.

+--------------+---------------------------------------------+--------------------------------+
|    Begriff   |                  Definition                 |            Beispiel            |
+--------------+---------------------------------------------+--------------------------------+
| Projekt      | Ein API-Projekt                             | Webanwendung                   |
+--------------+---------------------------------------------+--------------------------------+
| Repositorium | Eine Reihe von Projektmodulen               | Blog, Shop                     |
+--------------+---------------------------------------------+--------------------------------+
| Service      | Einem Projektmodul zugeordnete Datenmodelle | Post, Autor, Product, Category |
+--------------+---------------------------------------------+--------------------------------+
| Feld         | Einem Service zugeordnete Attribute         | title, name, color, parent     |
+--------------+---------------------------------------------+--------------------------------+

Ihr API-Projekt könnte beispielsweise eine Webanwendung sein, die unter anderem verschiedene Module wie einen Blog und einen Onlineshop beinhaltet. Jedes Modul besteht aus entsprechenden Services. Das Blog-Modul könnte unter anderem einen ``Post``-Service umfassen, der datenbanktechnisch Ihre Blog-Einträge abbildet. Das Shop-Modul könnte einen ``Product-`` und ``Category``-Service beinhalten, welche Produkte und Kategorien in Ihrer Datenbank repräsentieren. Einem ``Post``-Service könnte ein ``title``-Attribut zugeordnet sein, der den Titel Ihres Blog-Posts darstellt. Ein ``Product``-Service könnte ein ``color``-Attribut enthalten, über den Sie die Farbe eines in Ihrer Datenbank befindlichen Produkte persistieren können. Der ``Category``-Service könnte ein ``parent``-Attribut beinhalten, welcher Ihren API-Konsumenten die übergeordnete Kategorie anzeigt.
