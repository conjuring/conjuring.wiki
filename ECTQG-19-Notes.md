[Work currently going on at [`darribas:ectqg19`](https://github.com/darribas/conjuring/tree/ectqg19)

Things done to get it to work:

- Move `git` operations to WSL on Windows (because of [`#36`](https://github.com/conjuring/conjuring/issues/36))
- Replace base Docker image with `darribas/gds:3.0`
- Turn off `apt-get` updates ([`#35`](https://github.com/conjuring/conjuring/issues/35))
- [Optional] Turn off `pip` and `conda` installs (`darribas/gds:3.0` includes everything)

To personalise the build:

- Place `jupyterhub_config.py` with [JupyterLab setting](https://jupyterlab.readthedocs.io/en/stable/user/jupyterhub.html) to launch the Lab by default
- Place `materials` from [`ectqg-19`](https://github.com/rsbivand/ectqg19-workshop) on `custom/home_default`
- Extensions seem to work, at least after turning (on one user only!) the experimental extension manager (under settings)
- Specify an admin user by modifying the `jupyterhub_config.py` files in `custom/srv` to include the following line: `c.Authenticator.admin_users = {'admin'}`
- Note that you probably also want to specify Jupyter Lab by default with the following line in the config file: `c.Spawner.default_url = '/lab'`

## Results from Initial Deployment

Results from *basic* tests:

- Should probably split conjuring into `conjuring-platform` (serve JupyterHub from a Docker container on *any* machine) and `conjuring-hardware` (limited support for Linux servers incorporating tips on configuration and scripts to help set up the key pieces of hardware). Or similar.
- Can successfully serve over `eduroam` using built-in WiFi hardware but need to investigate whether user access constrained by network topology/security settings); *e.g.* can you only see machines one same subnet/netmask (at room or building level on one type of network); is there an 'air gap' between wireless/wired networks; or can you access the entire institution? Last of these would be ideal, but is unlikely...
- Would probably be good to always have a very small USB WiFi dongle to which the demonstrator can connect initially and/or a crossover cable (if required) that could be used to connect directly to the machine in order to complete site-specific configuration and deployment.
  - Need clear documentation for how to connect to a new (previously unseen) WiFi network using the on-board hardware (*i.e.* not yellow brick); *e.g.* have just arrived at the conference centre and been given some login credentials to use... if it would be better to serve conjuring over the built-in hardware (*i.e.* using their infrastructure, not relying on a tiny bus-powered router) how would I get `ncmli` to connect me to that infrastructure network?
  - Should have a prioritised list of networks to which conjuring attempts to connect (*e.g.* eduroam, then network X, then public... should starting your own network be the last resort?)
  - Without a viewable/clickable desktop, can we actually connect to networks that use the 'Click here to accept T&Cs' validation? Have managed to get X11 over SSH forwarding working (which might help, though the `nm-applet` doesn't seem to work), but this requires you to connect on one interface while the machine connects to a different one. An alternative to X11 would be `tight-vnc` or similar.
- Finding out the IP/name to use to connect/hand out to students proved a rather sudden and urgent need:
  - Setting up MDNS (`avahi daemon`) would be helpful by allowing you to connect using `conjuring.local` domain (having more than one machine on the same MDNS network is a problem to aspire to).
  - Have had to write a simple script that was installed in crontab to copy up (via passwordless scp/ssh) all active IPv4 addresses and a 'Last updated' line to `conjuring.reades.com`. This is a fairly handy fudge but there must be a better way to 'publish' this information widely. I suppose a Slack channel or something would work and be more secure than giving passwordless login to a remote site to a machine that is 'in the wild'.
  - DynDNS does *not* work very well since the update and propagation speed is so low -- it could be an hour before your new IP address is available. Moreover, most of the DynDNS libraries are trying to find your *externally facing* IP address (*e.g.* the university IP block, not the locally-accessible IP address on `eduroam`).

#### To do:

- [x] Add `admin` user to list of users with admin rights
- [x] Add full materials
- [x] Test on T1/NUC
- [ ] Test several connections with GLi router

#### Notes:

- Not at all clear that you can import customer Dockerfiles by changing the base.Dockerfile in /custom/.

- `conjuring` sets up the data for each user under `custom/home`. This is good because, if the container needs to be restarted, the data are still there. However, on re-building, this may cause issues (e.g. if a new item is placed on `custom/home_default`, it will not propagate to already created user folders). Be attentive

- Killing all conjuring images and containers:

  ``` bash
  docker ps -aqf "name=conjuring" --format="{{.Image}} {{.Names}} {{.ID}}" | grep "conjuring.latest" | cut -d' ' -f3 | xargs docker rm -f
  docker images --format="{{.Repository}} {{.Tag}} {{.ID}}" | grep "conjuring.latest" | cut -d' ' -f3 | xargs docker rmi
  ```

  
