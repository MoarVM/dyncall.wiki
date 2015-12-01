Welcome to the dyncall wiki!

# Sync Guide

## if you didn't have git-hg
* install https://github.com/cosmin/git-hg

## if you didn't clone the original dyncall repo
* git-hg clone http://hg.dyncall.org/pub/dyncall/dyncall

## if you didn't add https://github.com/MoarVM/dyncall.git to your cloned original dyncall repo
* git remote add origin https://github.com/MoarVM/dyncall.git

## Sync the git repo to the hg dyncall repo
* git pull --rebase

## Sync the hg dyncall repo to git repo
* git-hg pull
* git push