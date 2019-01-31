# GitHub Commands

## Cloning a repository
```
git clone https://github.com/onkarsalvi7/Machine_learning_codes.git
```

## Creating a new branch

Once you have cloned a repository, you do not want work directly on the master branch
you should create a new branch. to create a new branch use the following commands.

```
git checkout -b branch_name
```
This will create a new branch and switch to the new branch. Now you can see the all the branches present in your repository. by doing,
```
git branch
```
if you want to switch to a branch which is already present in your repository, you can use the following command.

```
git checkout <branch_name>
```

## Deleting a branch
If you want to delete a branch in the local repository, use the following command
```
git branch -d <branch_name>
```
If you want to delete a branch from the remote repository use the code below. Your remote branch will be ```origin``` if you want to delete a branch from the repository you cloned from.
```
git push <remote> --delete <branch_name>
```


## Commit a file and push it on GitHub
Once you have made all the changes you want, you want to commit your code to save your progress. You can do that by following the steps below.

1. Add the files you want to commit (**NOTE:** It a good practice to add and commit one file at a time)
```
git add <file_path>
```

2. Commit the added file.
```
git commit -m " <Message about the changes made> "
```

3. push the code to the remote branch. Your remote branch will be ```origin``` if you want to push the code to the repository you cloned from
```
git push <remote> <branch_name>
```
