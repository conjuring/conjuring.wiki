# A cli for `conjuring`

This document describes a proposal for a command line interface (cli) to the
`conjuring` package. The overall idea is to wrap most of the functionality
into a set of commands that can be executed from a shell given the package is
installed. 

**NOTE** - This document is written as an analogue to test-driven development,
"documentation-driven" development.

## Installation

The package is available through `pip``. To install it, you can:

```
pip install conjuring
```

`conjuring` requires the following packages installed and available:

- `docker`
- `docker-compose`
- XXXother librariesXXX

## Workflow vision

`conjuring` is designed as an integrated set of tools that will help you create a locally-served JupyterHub deployment. This means that you can develop a set of materials (e.g. tutorials for a workshop) and `conjuring` will help you deploy them to a machine that you can use on a local network for workshop participants or students.

This means that it is not meant for:

- Cloud deployments (i.e. there is very little security enforced); for this use
  case, you can check the integration of JupyterHub and Kubernetes.
- Single-user Jupyter servers. For a `docker` deployment of this, consider the
  `jupyter-stacks` project.

## Usage

Here is a typical use case for `conjuring`. You are working on materials for
an upcoming workshop that will host about 20 to 30 users. The event will be
short (e.g. 3h) so you do not want people to spend most of that time
installing a complex Python stack. On top of that, it is not clear you and/or
the attendants will have access to a good internet connection. 

In this context, `conjuring` will help you turn your materials into a ready-to-use JupyterHub deployment that you can launch and serve from a small machine through a local network (either existing or created on an ad-hoc basis from the server hardware). As an example, we have served `conjuring` deployments from Alleutia T1 micro-servers using an inexpensive travel router to up to ca. 15 people (depending on the demand your materials place
on the machine).

### Basic

Let's start with the basic `conjuring` workflow. First, we create a new
project:

```
conjuring project
```

This will create a new folder called `conjuring` with an initial template. If
you want that folder to be named differently (e.g. `jupyterjub_deployment`), you can instead run:

```
conjuring project --dest jupyterjub_deployment
```

More information is available by running:

```
conjuring project --help
```

The new folder has the following structure:

```
conjuring
|
|- custom
         |
         |- home
                |
         |- home_default
                        |
         |- shared
                  |
         |- srv
               |- jupyterhub_config.py
         |- apt.txt
         |- base.Dockerfile
         |- environment.yml
         |- requirements.txt
         |- users.csv
|- custom.json
|- src
      |
      |- cmd.sh
      |- conda.sh
      |- csv2useradd.sh
      |- env2conda.sh
|- docker-compose.yml
|- Dockerfile
|- Makefile
```

The first step to personalise this folder is to design the environment you
want to deploy. There are three ways to do that:

1. Edit `custom/base.Dockerfile`
1. Add packages to be installed by `pip` to `custom/requirements.txt`
1. Add packages to be installed by `conda` to `custom/environment.yml`
1. Add options to the launch of JupyterHub on
   `custom/srv/jupyterhub_config.py`

Once you're happy with the set up, you can populate the userspace every user
will see when they log in. There are two approaches to load up user spaces:

1. Add files the user will be able to see *and* edit to `custom/home_default`
1. Add files the user will only be able to see (e.g. data files) to
   `custom/shared`

Finally, set up user names and passwords that will be created to access
instances of the hub. There are two ways you can do this:

1. Manually. Edit `custom/users.csv` with as many rows as
users and comma-separated tuples of `user,pwd`. For example, if you want three
users (e.g. `user01`, `user02`, `user03`), all with the same password `t3st`,
your `custom/users.csv` will look like:

```
user01,t3st
user02,t3st
user03,t3st
```

1. Programmatically. `conjuring` includes a tool to create `custom/users.csv`. You can access help and details for it by running:

```
conjuring users --help
```

When you are happy with the setup, package the project into a docker container
that serves a JupyterHub by running from the base of the `conjuring` folder:

```
docker-compose up --build -d
```

This will build and start a `docker` container with JupyterHub running based
on the specifications set above. When you want to power it down, you can run:

```
docker-compose down
```

### Flexible customisation

On the basic setup described above, all the materials used in JupyterHub (e.g.
files available to each user upon login) live within the `custom` folder. If
your `conjuring` folder is a subfolder of a larger project, this can lead to
duplication of several files at best, and mismatch between the latest materials
you have written and the version that you copy to `custom`. To avoid this,
`conjuring` provides some flexibility in how you specify where materials are
stored.

This flexiblity is afforded by the `custom.json` file, which is really what
`conjuring` is looking at when building the container. Let's inspect what it
looks like when you create a new `conjuring` project:

```
{
"home": "custom/home",
"home_default": "custom/home_default",
"shared": "custom/shared",
"srv": "custom/srv",
"apt.txt": "custom/apt.txt",
"base.Dockerfile": "custom/base.Dockerfile",
"requirements.txt": "custom/requirements.txt",
"users.csv": "users.csv",
}
```

You can modify the paths specified above to point to different folders or
files. The paths should be relative to the folder where `custom.json` is
stored.

For example, imagine that the `conjuring` folder is a subfolder of a larger
folder containing all of your workshop materials. For the sake of simplicity,
imagine this is the file structure:

```
my_workshop_materials_folder
|
|- materials
            |
            |- notebooks
                        |- example.ipynb
            |- data
                   |- relatively_large.db
|- conjuring
```

where `conjuring` has the structured detailed above. If you want to build a
`conjuring` container that makes available `notebooks` in read/write mode to
every user and `data` only in read mode, you could change your `custom.json`
file to look like:

```
{
"home": "custom/home",
"home_default": "../materials/notebooks",
"shared": "../materials/data",
"srv": "custom/srv",
"apt.txt": "custom/apt.txt",
"base.Dockerfile": "custom/base.Dockerfile",
"requirements.txt": "custom/requirements.txt",
"users.csv": "users.csv",
}
```

When you `docker-compose up --build -d`, `conjuring` will pull user materials
from your folders as specified.