## Install BuildManager and DrushSubtree

* https://github.com/WhiteHouse/buildmanager
* https://github.com/whitehouse/drushsubtree

## Understand BuildManager Structure

| item | purpose |
|---------- | ------- |
| default  | "default" folder that is symlinked from sites|
|projects | folder for subtrees or custom and contrib modules|
|build.make | make file for custom modules, themes, libs|
|buildmanager.config.yml | buildmanager config|

## Custom modules and themes
These go in projects/ folder and are symlinked to the docroot

## Contrib modules we maintain
These go in projects/ folder as subtrees

## Contrib modules we don't maintain
These are listed in the build.make file

## Patches for Contrib modules
These are listed in the build.make file

