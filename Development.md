# Cryptopus Development 👩🏽‍💻

We're glad you want to setup your machine for cryptopus development 💃

## System Requirements

You need to have [Docker][docker] and _[docker-compose][doco]_ installed on your computer.
The free _Docker Community Edition (CE)_ works perfectly fine. Make sure your user is part of the docker group:
```bash
usermod -a -G docker $USER
```

[docker]: https://docs.docker.com/install/
[doco]: https://docs.docker.com/compose/install/

Additionally you need **git** to be installed and configured.
 
 🐧 This manual focuses on Linux/Ubuntu. Hitobito development also runs on other plattforms with some adjustments. 

## Preparation

First you need to clone this repository:

```bash
mkdir -p ~/git/ && cd ~/git/
git clone https://github.com/puzzle/cryptopus.git && cd ~/git/cryptopus
```

⚡ If your user id is not 1000 (run id -u to check), you need to export this as env variable: **export UID=$UID** before running any of the further commands. Maybe you want to add this to your bashrc.

## Start Development Containers

To start the Cryptopus application, run the following command in your shell:

```bash
docker-compose up -d
```

⚡ This will also install all required gems and seed the database, which takes some time to complete if it's executed the first time. You can follow the progress using `docker-compose logs --follow rails` (exit with Ctrl+C).

After the startup has completed (once you see `Listening on tcp://0.0.0.0:3000` in the logs), make sure all services are up and running:

```bash
docker-compose ps
```

This should look something like this:

```
      Name                     Command               State                                                              Ports                                                            
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
cryptopus_ember_1   ember-entrypoint ember serve     Up      0.0.0.0:4200->4200/tcp,:::4200->4200/tcp, 0.0.0.0:7020->7020/tcp,:::7020->7020/tcp, 0.0.0.0:7357->7357/tcp,:::7357->7357/tcp
cryptopus_rails_1   rails-entrypoint rails ser ...   Up      0.0.0.0:3000->3000/tcp,:::3000->3000/tcp 
```

Access the web application by browser: http://localhost:3000 and log in using *alice* and password *password*.

## Development

Start developing by editing files in this repository locally with your prefered editor. 

### Running rails tasks, console

For running tests, executing tasks like **rails routes** or starting the rails console in **development** environment, run the following command:

```bash
docker-compose exec rails bash
```

### HTTP request debugging with pry

For debugging with pry during a HTTP request, you can attach to the running docker container:

```bash
docker attach $(docker-compose ps | grep _rails_1 | cut -d ' ' -f 1)
```

For detaching after debugging, you use CTRL+p followed by CTRL+q

### Running Tests / Specs

There's 3 different kind of tests in Cryptopus:

#### Unit-/Controller Tests

Those are the Ruby-Land tests and are for testing the Rails backend.

To run a specific test file:
```bash
docker-compose exec rails bash
rspec spec/controllers/session_controller_spec.rb
```
or for even a specific test case, add the line number
```bash
rspec spec/controllers/session_controller_spec.rb:42
```

backend specs reside all in the **spec** folder: 

|folder|content|
|-|-|
|controllers|controller tests|
|integration|backend/api tests independent from controllers|
|migrations|tests for db migrations|
|policies|tests for pundit policies|

controllers, integration, migrations, policies, unit

#### Frontend Tests

#### End two End / System Tests



#### Preparations

To test with the latest frontend changes, build frontend assets first
```bash
docker-compose exec ember yarn build --prod
docker-compose exec rails /myapp/bin/prepare-frontend.sh
```

##### System Specs (end2end)

```bash
docker-compose exec rails bash
rspec --tag type:system spec/system/settings_system_spec.rb
```
You may have to prepend your commands within the docker rails bash with `bundle exec`

##### Frontend Specs

Simply visit [localhost:4200/tests](http://localhost:4200/tests)  
Edited tests will automatically restart when saved.

### Shutdown

🍺 finished work ? execute **docker-compose down** to shut down all running containers

### Updating Images

When the images of this project change, execute the following command to update them locally:

```bash
docker-compose build --no-cache
```

# Getting started

To get familiar with the technology Cryptopus is using, walk your-self through any of the following tutorials:

## Frontend ⚡
If you're not already familiar with emberjs, look out for any getting started guides or use one of the following:


- [Official EmberJS getting started][emgui]
- [Frontend getting started](https://github.com/puzzle/cryptopus/blob/master/frontend/README.md)

To contribute for the frontend, it is recommended that you've preinstalled the [Ember Inspector for Chrome][emberinch] or [for Firefox][emberinfi]. 

You can also take a look into the [Ember CLI][ember] which makes creating components and running tests, etc... a lot easier.

[ember]: https://ember-cli.com/
[emberinch]: https://chrome.google.com/webstore/detail/ember-inspector/bmdblncegkenkacieihfhpjfppoconhi
[emberinfi]: https://addons.mozilla.org/en-US/firefox/addon/ember-inspector/
[emgui]: https://guides.emberjs.com/release/tutorial/part-1/

## Backend 🏢
A good way to familiarize yourself with Rails, is to carefully work through this tutorial:

- [Official Rails tutorials][ratut]

[ratut]: https://guides.rubyonrails.org/getting_started.html

# Development Process
## Before a Pull Request
1. Write tests (TDD)
2. Implementation
3. Remove all console outputs
4. Remove unnecessary comments
5. Remove or translate German comments
6. Remove dead code
7. Run Rubocop (code style check) 
`rake rubocop`
8. Run all Tests 
`rake`
9. Manual testing ok?
10. Update CHANGELOG.md
11. Comply with Git Workflow (Commit/Push/Rebase)
12. Travis CI green?

## Before Release
1. Check CHANGELOG.md
2. Check VERSION.md
3. Tag the new release with `git tag ...`
4. Merge into stable branch
5. Update VERSION.md on master branch


