<!---
{
  "id": "78f6fae8-ab1d-49ec-b0c9-733289c6bce0",
  "teaches": "Git: Working with Multiple Remotes",
  "depends_on": ["462165a5-597f-4f2d-9e2b-79d8f4de19da"],
  "author": "Stephan Bökelmann",
  "first_used": "2026-12-11",
  "keywords": ["git", "remote", "origin", "mirror", "set-url", "migration"]
}
--->

# Git: Working with Multiple Remotes

## 1) Introduction
So far, every repository you worked with knew exactly one other repository, and it was called `origin`. This name is only a convention: `git clone` creates a remote with that name, nothing more. A repository can know **any number of remotes**, each with its own name, its own URL and its own set of remote-tracking branches.

Multiple remotes appear in many everyday situations:

- a project lives on your own server **and** on a second machine that serves as a backup,
- a server is replaced and the repository has to **move** to a new address,
- you work on a personal copy of a project and want to follow the original at the same time (this is what `upstream` means in fork-based workflows).

In this exercise you manage remotes by hand: you add, rename, inspect, redirect and remove them, and you move a complete repository from one location to another.

You need two places that can hold a bare repository. Two different machines are ideal. Two different directories on the same remote machine work just as well.

### 1.1) Further Readings and Other Sources
- [Pro Git, Chapter 2.5: Working with Remotes](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes)
- [Git Documentation: git-remote](https://git-scm.com/docs/git-remote)
- [Git Documentation: git-clone, option --mirror](https://git-scm.com/docs/git-clone#Documentation/git-clone.txt---mirror)

## 2) Tasks
1. **Start with One Remote**: Create a bare repository `repos/multi.git` on your remote machine, clone it to your local machine, add a `README.md`, commit and push. Then inspect the remote:

   ```bash
   git remote -v
   git remote show origin
   ```

2. **Rename the Remote**: Give the remote a name that says what it is:

   ```bash
   git remote rename origin server
   git remote -v
   git branch -vv
   git branch -r
   ```

   Observe that the remote-tracking branch and the upstream of `master` were renamed along with it.

3. **Create a Second Home**: Create a second, empty bare repository. Use a second machine if you have one, otherwise a second directory:

   ```bash
   ssh <your-user>@<second-host> 'git init --bare repos/multi-backup.git'
   ```

4. **Add the Second Remote**: Back in your local clone:

   ```bash
   git remote add backup <your-user>@<second-host>:repos/multi-backup.git
   git remote -v
   git push backup master
   git branch -r
   ```

5. **Let the Remotes Drift Apart**: Create a new commit and push it **only** to `server`. Then compare:

   ```bash
   git fetch --all
   git log --oneline --graph --all
   git status
   ```

   Which of the two remotes does `git status` talk about, and why?

6. **Catch Up the Backup**: Push the missing commit to `backup` and verify with `git log --oneline --graph --all` that `server/master` and `backup/master` point to the same commit.

7. **Fetch from One, Push to Another**: Create a branch `experiment`, commit something on it and publish it only on `backup`, with `backup` as its upstream:

   ```bash
   git switch -c experiment
   echo "Trying something" > experiment.txt
   git add experiment.txt
   git commit -m "Start experiment"
   git push -u backup experiment
   git branch -vv
   ```

   Your two local branches now track two different remotes.

8. **Redirect a Remote**: Imagine the server gets a new address. Create a third bare repository `repos/multi-new.git`, then point the existing remote to it instead of creating a new one:

   ```bash
   git remote set-url server <your-user>@<your-remote-host>:repos/multi-new.git
   git remote -v
   git push server master
   ```

9. **Move a Complete Repository**: Pushing branch by branch is tedious and easily forgets tags or branches. A *mirror* transfers every reference. In a temporary directory:

   ```bash
   git clone --mirror <your-user>@<second-host>:repos/multi-backup.git
   cd multi-backup.git
   git push --mirror <your-user>@<your-remote-host>:repos/multi-new.git
   ```

   Check with `git ls-remote <your-user>@<your-remote-host>:repos/multi-new.git` that the branch `experiment` has arrived as well.

<details>
  <summary>Careful with --mirror</summary>
  <code>git push --mirror</code> makes the target look exactly like the source. References that exist only on the target are <strong>deleted</strong>. Use it to fill a new, empty repository, not to synchronise two repositories that are both in use.
</details>

10. **Clean Up**: Remove the remote you no longer need and look at what is left:

    ```bash
    git remote remove backup
    git remote -v
    git branch -r
    git branch -vv
    ```

## 3) Questions
1. What information does Git store for a remote, and in which file inside `.git` can you find it?
2. Why does `git status` only compare your branch to one remote, even if several are configured?
3. What is the difference between `git remote rename`, `git remote set-url` and removing and re-adding a remote?
4. What does `git fetch --all` do that `git fetch` does not?
5. What happened to the upstream of `experiment` after you removed the remote `backup` in Task 10?
6. What is the difference between `git clone` and `git clone --mirror`?
7. Why is `git push --mirror` dangerous on a repository that other people push to?

## 4) Advice
Give remotes names that describe their role. `origin` is fine for the place you cloned from, but `server`, `backup` or `upstream` make a `git push` much harder to send to the wrong place. Before any push that you are not completely sure about, run `git remote -v` and read the URL.

The fork-based workflow on GitHub is nothing more than an application of what you practised here: one remote for your personal copy and one for the original project. You will meet it again in [Git: Fork and Sync with the Original Repository](https://github.com/STEMgraph/7d3bb490-8826-464b-9e97-1f7703b2e40b).
