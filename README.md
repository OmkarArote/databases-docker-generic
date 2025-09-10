Databases — mongo & redis

This directory contains simple Docker Compose setups for running MongoDB and Redis locally.

Structure
- mongo-docker/
  - docker-compose.yml  # Compose file for MongoDB
- redis-docker/
  - docker-compose.yml  # Compose file for Redis

MongoDB (mongo-docker)

Quick start
- Start MongoDB:
  docker-compose -f mongo-docker/docker-compose.yml up -d

- Stop MongoDB:
  docker-compose -f mongo-docker/docker-compose.yml down

Verify
- Check Mongo container:
  docker ps
  docker-compose -f mongo-docker/docker-compose.yml ps

- Connect from host (if port exposed):
  mongo --host localhost --port 27017
  or
  mongosh --host localhost --port 27017

Accessing Mongo in Docker
- Find the service name:
  docker-compose -f mongo-docker/docker-compose.yml config --services

- Open a shell in the running Mongo container (replace <service> with the service name):
  docker-compose -f mongo-docker/docker-compose.yml exec <service> bash
  # or
  docker-compose -f mongo-docker/docker-compose.yml exec <service> sh

- Or use docker directly (find container id/name with docker ps):
  docker exec -it <container_id_or_name> bash

- Start the Mongo shell inside the container:
  mongo
  or (newer images):
  mongosh
  # To authenticate, add -u <user> -p <password> and any --authenticationDatabase as needed

Redis (redis-docker)

Quick start
- Start Redis:
  docker-compose -f redis-docker/docker-compose.yml up -d

- Stop Redis:
  docker-compose -f redis-docker/docker-compose.yml down

Verify
- Check Redis container:
  docker ps
  docker-compose -f redis-docker/docker-compose.yml ps

- Connect from host (if port exposed):
  redis-cli -h localhost -p 6379

Accessing Redis in Docker
- Find the service name:
  docker-compose -f redis-docker/docker-compose.yml config --services

- Open a shell inside the Redis service (replace <service> with the service name):
  docker-compose -f redis-docker/docker-compose.yml exec <service> bash
  # or sh if bash is not available:
  docker-compose -f redis-docker/docker-compose.yml exec <service> sh

- Or use docker directly (find container id/name with docker ps):
  docker exec -it <container_id_or_name> bash

- Run redis-cli inside the container:
  redis-cli
  # Or directly from the host via docker-compose:
  docker-compose -f redis-docker/docker-compose.yml exec <service> redis-cli

Notes
- Inspect each docker-compose.yml for configured ports, environment variables, credentials, and volumes.
- Data persistence and credentials (if any) are defined in the respective compose files.
- View logs:
  docker-compose -f <folder>/docker-compose.yml logs -f