************
Installation
************

Wenn Sie *AaaS-API* ausprobieren möchten, verwenden Sie bestenfalls die sich in der `README.md`_ befindliche Installationsanleitung aus unserem öffentlich zugänglichen *Github Repositorium*.

Wir stellen Ihnen Konfigurationsdateien für `Docker Compose`_ zur Verfügung, mit denen Sie *AaaS-API* isoliert vom Rest Ihres Systems betreiben können. Wenn Sie zur Orchestrierung der für *AaaS-API* benötigten Dienste keine Containervirtualisierung mit `Docker`_ verwenden wollen, sondern zur Ausführung stattdessen eine virtuelle Maschine wie `Vagrant`_  bevorzugen oder wenn Sie unsere Applikation nativ auf einem Ihrer Rechner betreiben möchten, dann muss Ihr System eine Reihe an Anforderungen erfüllen.

Unsere Konfigurationsdateien zur Dienstekomposition mit Docker decken alle Anforderungen an das Endsystem ab. Wir empfehlen dementsprechend sowohl für ihre Entwicklungs- als auch für Ihre Produktivumgebung die Verwendung von Docker. Zur Verwaltung Ihrer Docker-Umgebungen empfehlen wir `Portainer`_ oder `Rancher`_.

Anforderungen
-------------

- Anwendungsserver: `PHP`_ in der Version >= 7.1.3 und `Composer`_ zur Verwaltung von Drittanbieterabhängigkeiten.
- Webserver: Wir empfehlen `Nginx`_. Sie finden eine Konfigurationsdatei für PHP-FPM unter *config/docker/etc*.
- Datenbankserver: Wir empfehlen `MariaDB`_ in der Version >= 10.2.7. Sie können auch `MySQL`_ in der Version >= 5.7.8 benutzen.
- Cacheserver: `Redis`_
- Versionsverwaltungssystem: `Git`_
- `OpenSSL`_ zur Erzeugung kryptografischer Schlüssel.

.. _README.md: https://github.com/siewert87/aaas-api/blob/master/README.md
.. _Docker Compose: https://docs.docker.com/compose/
.. _Docker: https://www.docker.com/
.. _Vagrant: https://www.vagrantup.com/
.. _Portainer: https://www.portainer.io/
.. _Rancher: https://rancher.com/
.. _PHP: https://php.net/
.. _Composer: https://getcomposer.org/
.. _Nginx: https://www.nginx.com/
.. _MariaDB: https://mariadb.org/
.. _MySQL: https://www.mysql.com/
.. _Redis: https://redis.io/
.. _Git: https://git-scm.com/
.. _OpenSSL: https://www.openssl.org/