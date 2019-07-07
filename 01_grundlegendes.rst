*************
Grundlegendes
*************

Um eine API erstellen zu können, sind eine Reihe von Vorkehrungen notwendig. So muss beispielsweise ein Datenbankentwickler ein entsprechendes Schema konzipieren und bereitstellen und ein Programmierer Schnittstellen entwickeln und implementieren, damit Klienten, Applikationen oder Drittanbieter auf das Datenbanksystem zugreifen können.

Mit AaaS-API können Sie programmatisch PHP-APIs generieren und veröffentlichen. Wir stellen Ihnen Schnittstellen zur Verfügung, mit denen Sie sowohl Datenbankschemata entwickeln können als auch entsprechende Programmierschnittstellen für Ihre API-Konsumenten.

Begrifflichkeiten
-----------------

AaaS-API bietet die Möglichkeit, ihre API-Projekte in Form von Repositorien zu modularisieren. Einem Repositorium widerum werden eine Reihe von Services zugeordnet, welche ihrerseits Tabellen in Ihrem Datenbanksystem abbilden.

+--------------+---------------------------------------------+--------------------------------+
|    Begriff   |                  Definition                 |            Beispiel            |
+--------------+---------------------------------------------+--------------------------------+
| Projekt      | Ein API-Projekt                             | Webanwendung                   |
+--------------+---------------------------------------------+--------------------------------+
| Repositorium | Eine Reihen von Projektmodulen              | Blog, Catalog                  |
+--------------+---------------------------------------------+--------------------------------+
| Service      | Einem Projektmodul zugeordnete Datenmodelle | Post, Autor, Product, Category |
+--------------+---------------------------------------------+--------------------------------+

Ihr API-Projekt könnte beispielsweise eine Webanwendung sein, die unter anderem verschiedene Module wie einen Blog und einen Onlineshop beinhaltet. Jedes Modul besteht aus entsprechenden Services. Das Blog-Modul könnte einen Post-Service beinhalten, der datenbanktechnisch Ihre Blog-Einträge abbildet. Das Catalog-Modul könnte einen Product- und Category-Service beinhalten, welche Produkte und Kategorien repräsentieren.
