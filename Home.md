# Welcome!

The [mastodon project](http://joinmastodon.org/) has a great getting started guide for installing mastodon and running it on a server, but it's so focused on starting it up that keeping it running or selecting appropriate hardware to start is an exercise left to the reader. 

This project started as a way to start up a mastodon instance for kcmo.social on digital ocean in a way that is inexpensive to start, upgrade-able as new versions come out, and scale-able in case the instance grows in popularity.

Hopefully this project makes it even easier for others to start up their own instances.

## General plan

Run mastodon web, mastodon streaming, sidekiq, nginx, and redis in docker swarm.  Use nginx for SSL termination and lets encrypt certificate handling.  Run postgresql on a dedicated droplet. 

## Contributing

Here are some things that need doing in no particular order
* Create a postgresql droplet
* Provision the postgresql droplet with postgresql, db backups, a mastodon database, user, and password
* Create the swarm worker nodes
* Provision the droplets by creating a swarm and joining the droplets
* Update any comments that are unclear or missing links
* Try it out and correct anything that is missing, wrong, or confusing
* Generate some documentation for placing tasks 

