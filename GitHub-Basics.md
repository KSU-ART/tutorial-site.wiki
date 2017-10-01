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

#### download a repo
1. go to the folder you want to download it to
    1. open powershell (windows) or the terminal (linux)
    2. use ```cd``` to go to the folder you want
1. ```git clone <https://github.com/username/reponame.git>```
    1. (without the <>. <> just means change it to what you want.)

#### save changes
1. ```git status```
2. ```git add <changed files>```
3. ```git status``` (the desired changes to upload should be green)
4. ```git commit -m "<what changes you made>"```

#### upload changes
1. **save changes**
2. ```git push```