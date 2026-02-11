By default, our services are configured to run in a single docker-compose network. This page provides detail on how to operate and change these services including running services locally.

<p align="center">
<img width="371" height="301" alt="ArchDiagram" src="https://github.com/user-attachments/assets/d97dc9f5-4b52-4e82-9e9e-d547e8f5ca00" />
</p>


# Secrets

The following secrets can be provided. When running in docker, these are assumed to be in the root directly.

| Secrets File                         | Value                                                                           |
|--------------------------------------|---------------------------------------------------------------------------------|
| EP_POSTGRES_PASSWORD_FILE.txt        | defaults to `elemental`                                                         |
| EP_VISUAL_CROSSING_API_KEY_FILE.txt  | If you're using Visual Crossing, get an API key from your account administrator |
| OPEN_METEO_API_KEY_FILE.txt          | If you're using OpenMeteo, get an API key from your account administrator       |
| EP_RENEWABLES_NINJA_API_KEY_FILE.txt | Create an account and generate a free API key for yourself                      |
| EP_RE24_API_KEY_FILE.txt             | Not applicable to the OSS release                                               |

# Environment Variables

| Environment Variable | Default | Guidance |
| --- | --- | --- |
| EP_OPTIMISATION_SERVICE_URL | [http://optimisation:8761](http://optimisation:8761) | Docker: leave unchanged. <br>local development: change to `localhost:8761` |
| EP_DATA_SERVICE_URL         | http://data:8762                                     | Docker: leave unchanged. <br>local development: change to `localhost:8762` |
| EP_DATABASE_HOST            | db                                                   | Docker: leave unchanged. <br>local development: change to `localhost` |


## Troubleshooting

The following docker commands are useful starting points

- `docker ps` list all running containers. Use `docker ps -a` to include stopped containers
- `docker images` list all images downloaded on to your machine.
- `docker logs $container_id` see the logs for a given service


### Docker secrets mounting

Secrets are mounted when you first run `docker compose up`. For legacy reasons, docker will create an empty directory for any secrets that are not present. If you ever try to replace one of these directories with a file afterwards you will see a cryptic error like this:

` Are you trying to mount a directory onto a file (or vice-versa)? Check if the specified host path exists and is the expected type`

Equally, if you try to remove a secret to fallback to the default value, you will see an error like this:

`Error response from daemon: invalid mount config for type "bind": bind source path does not exist`

In both instances, you will need to remove the mounts before you can continue. The easiest way to do this is to force docker to recreate the data container by starting the services with `docker compose up --force-recreate`

## How do I

### Delete the database and create a clean instance?

1. Drop the volume by running `docker-compose down -v`
2. Restart the services with `docker compose up`


### Run one or more of the services locally?

1. Comment out those services in `docker-compose.yml`
2. Set `network_mode: host` and adjust the environment variables following the table above
3. Follow the instructions in the README for the service(s) you wish to run locally

### Use a native database?

1. Set up your database by running each of the `data_service/migrations/*.up.sql` files in sequence.
2. Comment out the `db` service in `docker-compose.yml`
3. Set`EP_DATABASE_HOST` and `EP_POSTGRES_PASSWORD` appropriately for your configuration

