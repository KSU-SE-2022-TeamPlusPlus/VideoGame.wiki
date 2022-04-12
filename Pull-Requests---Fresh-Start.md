# I'm ready to start working on a new feature in a new branch

Let's say that you're just getting ready to work on the feature you've been assigned -- before any commits have happened. This is the easy mode!

First, let's make a feature branch:
```bash
git branch myNewBranchName
#          ^^^^^^^^^^^^^^^ something like 'debugHitboxVisual' or 'sceneManager'
```

Next, let's switch to our new branch:
```bash
git checkout myNewBranchName
```

And then we do work on this branch...
- ...add some commits,
- ...do some testing,
- ...okay, [it's ready to become a pull request](Pull-Requests---Final)!
