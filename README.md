## About

[Anope](https://anope.org) is an open source set of IRC Services. This repository contains a web panel for Anope. Before 2.2 this web panel was shipped with Anope but was moved to its own repository because of concerns about its reliability.

## Installation

```sh
cd /path/to/src/anope
git clone https://github.com/anope/webcpanel.git modules/webcpanel
./Config -quick
make -Cbuild install
```

## Configuration

1. Ensure that you have the httpd module loaded.
2. Rename and edit `webcpanel.example.conf` to match your network.
3. Include your new config file from `anope.conf`.

