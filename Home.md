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

## Nice aliases
Here are some nice aliases you can set for your terminal
```
alias dcc='docker rm $(docker ps -aqf status=exited)'
alias dci='docker rmi $(docker images -qf dangling=true)'
alias dli='docker images'
alias dmeval='eval "$(docker-machine env default)"'
alias dmstart='docker-machine start && eval "$(docker-machine env default)"'
alias dps='docker ps'
alias dpsa='docker ps -a'
```