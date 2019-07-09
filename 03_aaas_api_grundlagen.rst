.. highlight:: sh

***********************
Grundlagen der AaaS-API
***********************

Wenn Sie *AaaS-API* erfolgreich installiert haben, können Sie anfangen Ihre Projekte, Repositorien und Services anzulegen. Wenn Sie damit fertig sind, erstellt unsere Anwendung aus Ihren Projekten sowohl Datenbankschemata als auch entsprechende Programmierschnittstellen, die anschließend von Ihren API-Konsumenten benutzt werden können. Dabei sind eine Reihe von Besonderheiten zu beachten, die wir Ihnen im Folgenden näher bringen wollen.

Endpunkt-Präfixe
----------------

Wir separieren die von Ihnen entworfenen und von uns erstellte API von unserem System mittels URI-Präfixen. So können Sie unsere API-Ressourcen vor Ihren API-Konsumenten verbergen respektive später die Zugangsberechtigungen per Zugriffslisten (ACL) steuern.

+-----------------+-----------------------------------------------------------------+
|  **URI-Präfix** |                       **Definition**                            |
+-----------------+-----------------------------------------------------------------+
| /aaas           | Zugriff auf Ressourcen zur Generierung Ihrer API (Unser System) |
+-----------------+-----------------------------------------------------------------+
| /api            | Zugriff auf Ressourcen der von uns generierten API (Ihr System) |
+-----------------+-----------------------------------------------------------------+

AaaS-API HTTP-Header
--------------------

Unser System kann API-Ressourcen in unterschiedlichen Formaten serialisieren und deserialisieren. So unterstützen wir neben *JavaScript Object Notation* (JSON) auch *JavaScript Object Notation für verlinkte Daten* (JSON-LD). Eventuell werden wir in Zukunft weitere Formate anbieten. Je nachdem, in welchen Format Sie Ihre Anfragen stellen oder in welchem Format Sie unsere Antworten erwarten, müssen Sie entweder einen *HTTP-Header* bei der Anfrage mitschicken oder einen *Format-Suffix* an die entsprechende *API-URI* anhängen.

+--------------------------------+------------------------------------------------------------------------------+
|        **HTTP-Header**         |                              **Definition**                                  |
+--------------------------------+------------------------------------------------------------------------------+
| accept: application/json       | Ihr HTTP-Client akzeptiert nur JSON. Die API antwortet im JSON-Format        |
+--------------------------------+------------------------------------------------------------------------------+
| Content-Type: application/json | Sie schicken im HTTP-Request-Body valides JSON                               |
+--------------------------------+------------------------------------------------------------------------------+

Als Alternative dazu können Sie auch einen *Format-Suffix* anhängen::

    https://API_HOST/API_RESSOURCE.json

Der API-Server antwortet dann im *JSON-Format*.

AaaS-API HTTP-Requests
----------------------

Wenn Sie *AaaS-API* ohne unsere grafische Benutzeroberfläche verwenden oder wenn Sie eine eigene Benutzeroberfläche entwickeln möchten, dann müssen Sie sich mit unseren API-Endpunkten vertraut machen. Bei unseren *API-URIs* gilt grundsätzlich, dass Sie mit Ihrem *HTTP-Client* die entsprechende *HTTP-Methode* angeben und anschließend eine *HTTP-Anfrage* an einen unserer API-Endpunkte stellen::

    {HTTP_METHOD} https:// {AAAS_API_HOST} /aaas/ {AAAS_API_RESOURCE} . {FORMAT} ? {PARAMS[]=value}

``FORMAT`` und ``PARAMS`` sind dabei optional. Um sich eine Liste aller Projekte ausgeben zu lassen, könnten Sie folgende *HTTP-GET*-Anfrage stellen::

    GET https://localhost/aaas/projects

Wenn Sie statt der Kollektion nur auf eine einzelne Ressource zugreifen möchten, dann müssen Sie noch einen eineindeutigen Schlüssel angeben, der für jede unserer und später auch Ihrer API-Ressourcen existiert::

    GET https://localhost/aaas/projects/{id}

AaaS-API HTTP-Methoden
----------------------

Unsere API stellt Ihnen applikationsübergreifend die HTTP-Methoden `GET`, `PUT`, `POST` und `DELETE` zur Verfügung.

+--------------+----------------------------------------------+
|  **Methode** |                **Definition**                |
+--------------+----------------------------------------------+
| GET          | Sie beziehen Ressourcen vom Server           |
+--------------+----------------------------------------------+
| POST         | Sie legen eine Ressource auf dem Server an   |
+--------------+----------------------------------------------+
| PUT          | Sie bearbeiten eine Ressource auf dem Server |
+--------------+----------------------------------------------+
| DELETE       | Sie löschen eine Ressource vom Server        |
+--------------+----------------------------------------------+