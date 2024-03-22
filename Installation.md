## Requirements
* [Docker Compose](https://docs.docker.com/compose/install/)

## Installation
1. Go into your local directory of choice:<br>
`cd my-favourite-dir`
2. Download [files](https://github.com/lorenzocasbarra/react-d3-dashboard/archive/refs/heads/main.zip) or clone the repository with:<br>
`gh repo clone lorenzocasbarra/react-d3-dashboard`
3. Build the Docker image from the docker-compose.yaml file:<br>
`docker-compose build`


## Run
To run the container:
1. Run the following from the same folder where you built the image:<br>
`docker-compose up`
2. Connect to [the dasboard](http://localhost:3000/)

To stop the container:
1.  Run the following:<br>
`docker-compose down`


