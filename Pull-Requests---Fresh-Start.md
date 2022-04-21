# I'm ready to start working on a new feature in a new branch

Let's say that you're just getting ready to work on the feature you've been assigned -- before any commits have happened. Either that, or you've made a few changes but haven't committed any of them to your local copy of main just yet.

In both of these cases, *you've lucked out*! This is the easy mode!

First, let's make a feature branch:
```bash
git branch myNewBranchName
#          ^^^^^^^^^^^^^^^ something like 'debugHitboxVisual' or 'sceneManager'
```

Next, let's switch to our new branch:
```bash
git checkout myNewBranchName
```

If you had some changes while working on `main`, they should carry over -- both `main` and your new branch are pointing to the same previous commit, so Git figures that it's fine to bring over your work.

Anyway, we then do some work on this branch:
- ...add some commits,
- ...do some testing,
- ...okay, [it's ready to become a pull request](Pull-Requests---Final)!
