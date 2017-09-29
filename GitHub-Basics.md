## GitHub basics
### Starting Q&A
* What is github?

It is "the" website used to back-up and share code. It allows you to easily work on a single project from multiple computers and with other people. It also saves history and 'undo' any change.

* What is a repository?

A repository -or repo- is a personalized website that you can upload your code to. You should usually make a separate repo for every large project that you start.

### How Do I ...?
#### make a new repo
1. go to [github.com](https://github.com) and sign in
2. go to [github.com/new](https://github.com/new)
3. name your repository
4. write a description of your project
5. click the checkbox for "initialize this repository with a README"
6. add .gitignore for python
7. add a liscense (MIT usually)

#### make changes to a repo
1. make sure you have write access to the repo.
    1. (if it is your repo, you have access)
2. clone the repo: (without the <>. <> just means change it to the one you want.)

    ```git clone <https://github.com/username/reponame.git>```

3. to be continued...
#### upload your changes
1. ```git status```
2. ```git add <changed files>```
3. ```git status``` (the desired changes to upload should be green)
4. ```git commit -m "<what changes you made>"```
5. ```git push```