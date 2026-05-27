## Git related

![https://xkcd.com/1597/](https://imgs.xkcd.com/comics/git.png )

### Create a branch from unstaged/uncommitted changes on main

> Context: I'm working on `main` adding a simple feature. After a few minutes I realize it was not so simple and it would have been better to work on a new branch.
>
> This always happens to me and I have no idea how to switch to another branch and take all these uncommitted changes with me leaving the `main` branch clean.

See [this question on Stackoverflow][so1] (if the changes are staged, unstage them first using: `git restore --staged filename` or `git restore --staged .` for all files at once).

The usual sequence is:

- `git switch -c new-feature` (create a new development branch)
- (do what you have to do)
- `git commit`
- `git switch main`
- `git merge --squash new-feature` (merge the new feature)
- `git push origin main`
- `git branch -d new-feature` (delete the local development branch)
- `git push origin --delete new-feature` (possibly delete the development branch from the central repository)

### How to find the changeset that introduced a bug

It often happens that you realize that something is broken and that it has been broken for a while. With `git bisect`, you can figure out exactly when it became broken. When you know that, it is often much easier to fix the problem.

It works like this. You start by marking the current revision as bad since it contains the bug:

```Shell
$ git bisect bad
You need to start by "git bisect start"
Do you want me to do it for you [Y/n]? y
```

You then jump back in history to a point where you hope the bug is not present:

```Shell
$ git checkout HEAD~100
Note: checking out 'HEAD~100'.
```

You have to test your software at this revision and if the bug is not present, then you can mark it as good:

```Shell
$ make tests
...
$ git bisect good
Bisecting: 675 revisions left to test after this (roughly 10 steps)
```

If `HEAD~100` is known to be good you can directly issue the command `git bisect good HEAD~100`.

When you marked it as good, Git updated your working copy to a place roughly in the middle between the good and bad changesets. You now have to test this changeset and mark it good/bad.

```Shell
$ make tests
...
$ git bisect good
Bisecting: 337 revisions left to test after this (roughly 9 steps)
```

Continue like this until Git has narrowed the search down to a single changeset.

You still have to do the debugging yourself, but using `git bisect` saves you from keeping track of which changesets you have already tested and which you still need to test.

When you're finished using the `git bisect` command in a repository, you can use the `git bisect reset` command to drop the information it was using to drive your search.

### View the change history of a file

Use

```Shell
gitk filename
```

or, to follow *filename* past renames:

```Shell
gitk --follow filename
```
Since `gitk` isn't part of the basic git package, you can also consider:

```Shell
git log -p filename
```

The `-p` option lets Git generate the patches for each log entry.

## Emacs related

![https://xkcd.com/378/](https://imgs.xkcd.com/comics/real_programmers.png)

### Using `ediff` as `git mergetool`

Add the following sections to the `.gitconfig` file (code from [here][so2]):

```
[merge]
    tool = ediff
[mergetool.ediff]
    cmd = emacs --eval \"\
(progn\
  (defun ediff-write-merge-buffer ()\
    (let ((file ediff-merge-store-file))\
      (set-buffer ediff-buffer-C)\
      (write-region (point-min) (point-max) file)\
      (message \\\"Merge buffer saved in: %s\\\" file)\
      (set-buffer-modified-p nil)\
      (sit-for 1)))\
  (setq ediff-quit-hook 'kill-emacs\
        ediff-quit-merge-hook 'ediff-write-merge-buffer)\
  (ediff-merge-files-with-ancestor \\\"$LOCAL\\\" \\\"$REMOTE\\\"\
                                   \\\"$BASE\\\" nil \\\"$MERGED\\\"))\"
```

Now when you run `git mergetool`, Emacs will be used (just edit the conflicting merge, save and exit to proceed to the next one).

### Convert DOS to Unix line terminator via Emacs

To convert the line ending for existing files a useful command to remember is:

```Emacs
M-x set-buffer-file-coding-system RET iso-8859-15-unix
```
(`undecided-unix` is another valid option)

and now save the file with its new buffer coding system:

```Emacs
C-x C-s
```

### Code completion via Irony-Server

- To generate the required `compile_commands.json` file use `$ cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -B build/ src/`
- After Clang / Irony-package upgrades re-run `M-x irony-install-server RET`
- Insights: [C/C++ Completion in Emacs][c_completion_emacs] and [Github emacs_cpp_completion][emacs_cpp_completion]

### AI assisted development

- We use [my_codex] package for integrating OpenAI Codex CLI into Emacs.

## Other areas

### Debug vs Release in CMake

It's generally best to do an *out of source* build. From the `ultra/src` directory:

#### Unix

```Shell
$ cmake -DCMAKE_BUILD_TYPE=Release -B build/ src/
$ cmake --build build/
```

and for Debug:

```Shell
$ cmake -DCMAKE_BUILD_TYPE=Debug -B build/ src/
$ cmake --build build/
```

#### Visual Studio

For multi-configuration generators `CMAKE_BUILD_TYPE` doesn't work, build type must be specified at build time:

```Shell
$ cmake -B build/ src/
$ cmake --build build/ --config Release
```

and for Debug:

```Shell
$ cmake -B build/ src/
$ cmake --build build/ --config Debug
```


[c_completion_emacs]: https://cachestocaches.com/2015/8/c-completion-emacs/
[emacs_cpp_completion]: https://github.com/CachesToCaches/emacs_cpp_completion
[so1]: https://stackoverflow.com/q/2569459/3235496
[so2]: https://stackoverflow.com/a/1818855/3235496
[my_codex]: https://github.com/morinim/my_codex