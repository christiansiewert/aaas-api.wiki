************
Installation
************

Wenn Sie *AaaS-API* ausprobieren möchten, verwenden Sie bestenfalls die sich in der `README.md`_ befindliche Installationsanleitung aus unserem öffentlich zugänglichen *Github Repositorium*.

Wir stellen Ihnen Konfigurationsdateien für `Docker Compose`_ zur Verfügung, mit denen Sie *AaaS-API* isoliert vom Rest Ihres Systems betreiben können. Wenn Sie zur Orchestrierung der für *AaaS-API* benötigten Dienste keine Containervirtualisierung mit `Docker`_ verwenden wollen, sondern zur Ausführung stattdessen eine virtuelle Maschine wie `Vagrant VM`_  bevorzugen oder wenn Sie unsere Applikation nativ auf einem Ihrer Rechner betreiben möchten, dann muss Ihr System eine Reihe an Anforderungen erfüllen:

- Anwendungsserver (`PHP`_ >= 7.1.3)
- Webserver (`Nginx`_; Sie finden eine Konfigurationsdatei für PHP-FPM unter *config/docker/etc* )
- Datenbankserver (`MariaDB`_ >= 10.2.7)
- Cacheserver (`Redis`_)

.. _README.md: https://github.com/siewert87/aaas-api/blob/master/README.md
`Docker Compose`_: https://docs.docker.com/compose/
`Docker`_: https://www.docker.com/
`Vagrant VM`_: https://www.vagrantup.com/
`PHP`_: https://php.net/
`Nginx`_: https://www.nginx.com/
`MariaDB`_: https://mariadb.org/
`Redis`_: https://redis.io/
