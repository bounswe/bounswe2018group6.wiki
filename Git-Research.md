Git is a famous version control organization which is founded by Linus Torvalds in 2005. It provides coordination on files that enables several people to work on it. It is commonly used in software but it's not restricted to only code files. Git is free software distributed under the terms of the GNU General Public License version 2.

Let's first start with seeing the version of Git.

```
git --version
```

It can be configured globally like this
```
git config --global user.email name@example.com
```

An empty repository can be initialized with
```
git init
```

Files can be add by giving it's path after *add* command. Let's first add all the files with dot.
```
git add . 
```

Status of repository can be retrieved with
```
git status
```

Commits can be done easily with *commit* command(Don't forget to add files before commit)
```
git commit
```

Go to particular commit with
```
git checkout commit_id   
```

Now we've worked on locally. Let's push our repository to remote.
```
git remote add origin https://github.com/some_username/cmpe352_project

```

Push to the remote. Arguments *-u origin master* are needed for the first time.
```
git push -u origin master
```

One of the great feature of Git is branch. We will use branches a lot in our CMPE 352 project. To create one
```
git branch some_cool_branch_name_here
```

Checkout on any branch with
```
git checkout branch_name
```

If we messed up we will delete the branch like that
```
git -d branch_name
```

As we've decided in the [Meeting 1](https://github.com/bounswe/bounswe2018group6/wiki/Meeting-%231:-08-02-2018) we will follow Git Flow convention in our project. A great [blog post can be found in this link.](http://nvie.com/posts/a-successful-git-branching-model/).

Main structure of GitFlow is this:

![GitFlow](http://nvie.com/img/git-model@2x.png)

Git is not limited to that of course. We will look from [this official documentation](https://git-scm.com/) when we need additional help.
