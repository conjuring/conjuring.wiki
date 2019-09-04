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

To do:

- [x] Add `admin` user to list of users with admin rights
- [ ] Add full materials
- [ ] Test on T1/NUC
- [ ] Test several connections with GLi router

Notes:

- `conjuring` sets up the data for each user under `custom/home`. This is good because, if the container needs to be restarted, the data are still there. However, on re-building, this may cause issues (e.g. if a new item is placed on `custom/home_default`, it will not propagate to already created user folders). Be attentive
- 