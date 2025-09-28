# Proxy Network

This app is used to establish an external docker network for other docker containers to connect to, for the benefit of nginx proxy manager.

This file replaces the typical workflow of running `docker network create proxy-net`.

To create the network, run `docker compose up -d`.

A dummy service is used to make the docker compose file work. The hello world service/container can be safely deleted.
