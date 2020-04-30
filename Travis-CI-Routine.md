Automated tests run for every **pull request** and for every **push** to the branches **master** and **stable**.  
Further, the build can be triggered **manually** and cron jobs can be defined to run **periodically**.

To manually start the build, you need to open the Travis [Repository](https://travis-ci.org/puzzle/cryptopus) and then under the **More Options** menu click **Trigger build**.

The Travis Routine is defined in the [config file](https://github.com/puzzle/cryptopus/blob/master/.travis.yml) and further the rake tasks are defined in [lib/tasks](https://github.com/puzzle/cryptopus/tree/master/lib/tasks).

You'll find the **Travis Repository** [here](https://travis-ci.org/puzzle/cryptopus).



