# I've already made local commits related to this new feature

Let's say you just made two commits to your own local copy of the main branch.
```bash
echo "Oh no, I just made two commits on main and not on my own feature branch!"
```

Keep this amount of local commits you made in your brain. If you don't
know it, use `git log` to count how many you have, stopping at whatever
commit has been labeled with "`origin/HEAD`". (and `q` to exit that view)

```bash
git log
```
```text
commit 4c706b7f514a64df31159db126afbb56a3f8ada1
Author: You <your.email@some.where>
Date:   Day Month DD HH:MM:SS YYYY -Timezone

    oh wait was this supposed to be on another branch

commit 9dcab14a7f5a8c8cbe50a5a11036ad419ddce1d9
Author: You <your.email@some.where>
Date:   Day Month DD HH:MM:SS YYYY -Timezone

    i love writing code and writing my new feature!

                                (there it is!) vvvvvvvvvvv
commit f49435[...]ee74e7c578f629 (origin/main, origin/HEAD, main)
Author: Someone Else <their.email@some.where>
Date:   Day Month DD HH:MM:SS YYYY -Timezone
```

So yeah, I didn't even have to scroll down (with the `hjkl` keys) to find
where the origin's HEAD is! This totals two commits (`4c706b` and `9dcab1`)
in my instance, but it will be something different in yours.

> Also, if you have VS Code, you can find the number of local commits in
> the bottom-left 🔁 icon - if you see "⬆ 4" then you have 4 local commits.
> (In this instance, "⬇ ??" is irrelevant)

Anyway, let's make this new branch and move the commits onto it!

First, let's make a feature branch:
```bash
git branch myNewBranchName
#          ^^^^^^^^^^^^^^^ something like 'debugHitboxVisual' or 'sceneManager'
```

Next, let's move our local copy of main back in time, before our last few local-only commits:

> This is **slightly-to-extremely hazardous**
> to your current uncommitted work! ([more info](https://stackoverflow.com/a/3528483/))
>
> **BACK UP** or **STASH** your local changes before doing this!

```bash
git reset --keep HEAD~2
#                    ^^ (tilde 2) means "move back 2 commits"
#                  you should replace it with your own count.
```

...and we're still doing this operation on the main branch.
We've yet to actually *switch* to the new branch, which is good!

Next, let's switch to our new branch:
```bash
git checkout myNewBranchName
```

And then we maybe do some more work on this branch.

Once the feature's done, you can move on to [making a pull request](Pull-Requests---Final)!
