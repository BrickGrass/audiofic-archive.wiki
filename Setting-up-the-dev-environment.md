# Required tools
- Docker (I would suggest docker desktop if you have never used it before)
- Ddev

# Steps
For the time being I am going to put this down in note form, I'll make it more friendly later on.

- Install your flavour of docker
- Install ddev
- Clone the repo
- Run `ddev config` (Or will I create a default config that I share with everyone via git? I assume not?)
    - Accept the default project name
    - The docroot is web
    - Create a drupal10 project
- Run `ddev start` to start the website locally
- Run `ddev composer install` to install dependencies
- Edit .ddev/config.yaml and ensure php version is 8.2
- 