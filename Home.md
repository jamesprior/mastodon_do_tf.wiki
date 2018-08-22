# Welcome!

The [mastodon project](http://joinmastodon.org/) has a great getting started guide for installing mastodon and running it on a server, but it's so focused on starting it up that keeping it running or selecting appropriate hardware to start is an exercise left to the reader. 

This project started as a way to start up a mastodon instance for kcmo.social on digital ocean in a way that is inexpensive to start, upgrade-able as new versions come out, and scale-able in case the instance grows in popularity.

## General plan

Run mastodon web, mastodon streaming, sidekiq, nginx, and redis in docker swarm.  Use nginx for SSL termination and lets encrypt certificate handling.  Run postgresql on a dedicated droplet. 