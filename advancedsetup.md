# Advanced Setup
## Selenium Grid
[Selenium Grid](https://www.selenium.dev/documentation/en/grid/) is a proxy server based on hub-nodes architecture. It facilitates easy process to run tests in parallel across multiple machines(nodes).

In Selenium Grid, one server acts as the hub that routes JSON formatted test commands to one or more registered Grid nodes. Tests contact the hub to obtain access to remote browser instances.

### Why [Docker](https://www.docker.com)?
You can install node browsers of desired versions and can spin up as many containers in parallel as you require.
Docker is also lightweight and does not use system resources like VM’s.
Whole infrastructure can be easily spin up and tear down with docker-compose.

Instead of dealing with the hassle of manually configuring and installing Selenium Grid, we can use official images from [Selenium Docker](https://github.com/SeleniumHQ/docker-selenium) to spin up a hub and several nodes.

Docker Desktop can be downloaded and installed from [here](https://docs.docker.com/docker-for-mac/install/).

### Selenium Docker Setup
[Docker Compose](https://docs.docker.com/compose/) is the simplest way to start a Grid.

1. To get up and running, add the following code to a new file called `docker-compose.yml` to the root directory of your project:

        version: '3.8'

        services:

        hub:
            image: selenium/hub:3.141.59
            ports:
            - 4444:4444

        chrome:
            image: selenium/node-chrome:3.141.59
            depends_on:
            - hub
            environment:
            - HUB_HOST=hub

        firefox:
            image: selenium/node-firefox:3.141.59
            depends_on:
            - hub
            environment:
            - HUB_HOST=hub

2. Pull and run the images using the command 

    `docker-compose up -d`

3. Once done, open a browser and navigate to the Selenium Grid console at http://localhost:4444/grid/console to ensure all is well.

4. Update the grid parameter to local in `.config/selenium.json` to start using the grid


        {
            "browser": "chrome",
            "height": null,
            "width": null,
            "headless": false,
            "downloadsPath": "./reports/downloads",
            "timeout": 5,
            "incognito": false,
            "grid": "local",
            "grids": {
                "local": "http://localhost:4444"
            }
        }