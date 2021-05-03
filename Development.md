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
mkdir -p ~/git/
git clone https://github.com/puzzle/cryptopus.git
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
          Name                         Command               State                 Ports               
-------------------------------------------------------------------------------------------------------
development_cache_1         docker-entrypoint.sh memca ...   Up      11211/tcp                         
development_db_1            docker-entrypoint.sh --sor ...   Up      0.0.0.0:33066->3306/tcp, 33060/tcp
development_mailcatcher_1   container-entrypoint mailc ...   Up      0.0.0.0:1080->1080/tcp, 8080/tcp                       
development_rails_1         rails-entrypoint rails ser ...   Up      0.0.0.0:3000->3000/tcp, 8080/tcp  
development_sphinx_1        sphinx-start                     Up      36307/tcp                         
development_worker_1        rails-entrypoint rails job ...   Up      8080/tcp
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

### Shutdown

🍺 finished work ? execute **docker-compose down** to shut down all running containers

### Updating Images

When the images of this project change, execute the following command to update them locally:

```bash
docker-compose build --no-cache
```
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


