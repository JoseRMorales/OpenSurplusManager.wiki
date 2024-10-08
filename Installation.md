# Installation

## As a Docker container

The recommended installation is using Docker Compose. With the following file:  [Compose File](https://github.com/JoseRMorales/OpenSurplusManager/blob/main/docker/compose.yaml)

And running:
`docker compose up -d`

## As a Home Assistant Add-on

Follow the installation in the [Add-on repository](https://github.com/JoseRMorales/OSM-HA-Addon)

## From code
> Not recommended, only for development or testing

Clone the repository or download the source code and install the required dependencies with `pip install -r requirements.txt`.

Then run it with `python -m opensurplusmanager`

Is recommended to use the code from the release package or git switch to the last available tag.