# Workflow

1. Checkout default branch. 

```
$ git checkout main
```

2. Create a new branch (one issue per branch is preferred).

```
$ git checkout -b branch-name
```

3. Commit changes (commit as often as possible).

```
$ git add . 
$ git commit -m "Descriptive commit message"
$ git push
```

4. Rebase default branch (`main` or `master`).

```
$ git rebase origin/main
```

5. Merge into appropriate branch (`staging` or `main` and `production`).

```
$ git push
$ git checkout staging
$ git merge branch-name
$ git push 
```

6. Deploy

```
...
```