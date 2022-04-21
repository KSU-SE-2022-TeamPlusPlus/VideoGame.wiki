# Okay, let's make a pull request

Finally, let's push this to the remote origin, to make a pull request:
```bash
git push -u origin myNewBranchName
```

And did you see that in the command's output?

```text
Remote: Create a pull request for ‘new_branch’ on GitHub by visiting:
Remote:   http://github.com/Organization/Repository/pull/new/myNewBranchName
```

So yeah, follow that link -- GitHub has a page that lets you write up
a small blurb about what the heck you changed. Then if you press
that green button to post it, it's ready for others to review!

This extra step of code review should improve code quality,
as others can push more commits (fixes for bugs, style changes)
before it gets merged into main. Plus, more eyes on your code
can stop that darn "Smartest Person in the Room" antipattern
before it happens!

That's all! Thanks for playing!

# Almost Forgot

Once you're done, jump back to the `main` branch to do this all over again for the next feature!

```bash
git checkout main
```
