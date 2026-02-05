By default, our services are configured to run in a single docker-compose network. This page provides detail on how to operate and change these services including running services locally.

<p align="center">
<img width="371" height="301" alt="ArchDiagram" src="https://github.com/user-attachments/assets/1afc1fe5-d584-4dc3-a056-0affb61f285a" />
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

