These install instructions will walk you through installing individual server components. Most users will prefer using [Lair Manager](https://github.com/lair-framework/lair/wiki/Lair-Manager) over this method.

For simplicity and for this guide to deal with various operating systems and configurations, each of these services will not run in the background. It is up to the reader to determine the best tools (upstart, systemd, etc) and configuration to use outside of this.

Lair requires the following services to be fully functional:
- [Lair App](https://github.com/lair-framework/lair) is the Meteor server used to drive the UI.
- [Lair API](https://github.com/lair-framework/api-server) is the HTTP JSON API used by drones to import and export data. This is also used for file uploads.
- [Mongodb](https://www.mongodb.org/downloads) is the database.
- Reverse HTTPS proxy which is used for TLS and to proxy requests to the app and API through a single service. We'll be using [Caddy](http://caddyserver.com/), but [nginx](http://wiki.nginx.org/Main) will also work.

## Mongodb

## Lair APP

## Lair API

## Reverse HTTPS Proxy