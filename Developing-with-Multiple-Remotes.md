## We serve two masters now
This workflow is a slight hack in which we list two "origins". When pushing branches they get pushed two both remotes. There isn't a way to add this to through the CLI so it must be done manually.

Hopefully we will have this automated in a buck type format soon.

## Git config file

The key is to add both remotes to the .git/config file:

```
[branch "master"]
  remote = origin
  merge = refs/heads/master
  rebase = true
[remote "origin"]
  url =  github_url
  url =  acquia_or_pantheon_url
  fetch = +refs/heads/*:refs/remotes/origin/*
[remote "acquia_or_pantheon"]
  url =  acquia_or_pantheon_url
  fetch = +refs/heads/*:refs/remotes/origin/*
[remote "github"]
  url = git@github.com:nuams/usaid-prototype.git
  fetch = +refs/heads/*:refs/remotes/github/*
```

## Managing Branches on Github
Github will almost always be the "workflow" remote. Feature branches will be managed there and merged in through the UI or through the command line. 

## 