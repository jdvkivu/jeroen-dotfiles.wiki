# Docker on Mac

## Usage
First you need to start dokcer machine and eval the ip address: 
```
docker-machine start && eval "$(docker-machine env default)"
```

Now you can use docker commands like `docker ps`. 
Run `docker-machine env` to see what ip address to use to target docker containers

## Installation
```
brew install docker
brew install docker-machine
brew install docker-compose
```

