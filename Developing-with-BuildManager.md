## What?
BuildManager is a Drush extension that:

1. enforces a structure for maintaining drupal instances
2. offers a Drush command that makes rebuilding a snap
3. makes using git subtrees as easy as possible

## Secret Sauce

### Key Concept: Git Subtrees FTW
Win =

1. Stay up to date with upstream projects
2. Contribute to those upstream project

### Key Concept: Never Directly Update Docroot

The main goal of this method is to separate the project into as modular pieces as possible. The way to enforce this is to rebuild the docroot from component pieces. Here is an example from DKAN on how this works:

```
projects/dkan  (subtree)
projects/example_module (subtree)
projects/client_name
projects/features
docroot/
docroot/sites/default --> ../../default
docroot/sites/all/modules/contrib (rebuilt from make)
docroot/sites/all/libraries (rebuilt from make)
docroot/sites/all/modules/client_name --> ../../../../projects/client_name
docroot/sites/all/modules/features --> ../../../../projects/features
docroot/sites/all/modules/custom/example_module --> ../../../../projects/example_module
```
In the scenario above "client_name" would be the name of the client. "Example module" would be a module that we are working on that we own on behalf of the client.

When a project is rebuilt the docroot is **_destroyed_**. The symlinks are recreated by commands in the buildmanager.config.yml.

The main goal of this method is to separate the project into as modular pieces as possible. The way to enforce this is to rebuild the docroot from component pieces. Here is an example from DKAN on how this works:

```
projects/dkan  (subtree)
projects/example_module (subtree)
projects/client_name
projects/features
docroot/
docroot/sites/default --> ../../default
docroot/sites/all/modules/contrib (rebuilt from make)
docroot/sites/all/libraries (rebuilt from make)
docroot/sites/all/modules/client_name --> ../../../../projects/client_name
docroot/sites/all/modules/features --> ../../../../projects/features
docroot/sites/all/modules/custom/example_module --> ../../../../projects/example_module
```
In the scenario above "client_name" would be the name of the client. "Example module" would be a module that we are working on that we own on behalf of the client.

When a project is rebuilt the docroot is **_destroyed_**. The symlinks are recreated by commands in the buildmanager.config.yml.
## Setup
#### Install BuildManager and DrushSubtree

* https://github.com/WhiteHouse/buildmanager
* https://github.com/whitehouse/drushsubtree

## Structure

#### Understand BuildManager Structure

| item | purpose |
|---------- | ------- |
| default  | "default" folder that is symlinked from sites|
|projects | folder for subtrees or custom and contrib modules|
|build.make | make file for custom modules, themes, libs|
|buildmanager.config.yml | buildmanager config|

#### Custom modules and themes
These go in projects/ folder and are symlinked to the docroot

#### Contrib modules we maintain
These go in projects/ folder as subtrees

#### Contrib modules we don't maintain
These are listed in the build.make file

#### Patches for Contrib modules
These are listed in the build.make file

## Rebuilding

Rebuilding needs to occur when upstream changes from subtrees or contrib modules, themes, or libraries are required or new subtrees or contrib items are added.

#### Updating Subtrees (and rebuild)
`` drush buildmanager-build ``

#### Updating specific subtress (without rebuild)

```
# just update the dkan project
drush subtree pull dkan
```

#### Rebuilding (without updating subtress)
These get rebuilt through drush make. You can use:

`` drush buildmanager-build  --no-subtree-updates``