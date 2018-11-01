Welcome to the string-matching-python wiki!
## Chapter 1




## Other Useful Information

Linter (PEP8/Flake) must be enabled when you are editing any LindyPlus code. 

Please make sure you use a code editor that supports Linter.

**To enable SublimeLiter for Python:**

1- Go to Package Control on Sublime text3, and then select -Install Package, sublimeLiter
2- Go to https://github.com/SublimeLinter/SublimeLinter, follow instructions to install 
3- When you install, the Sublime text gives you instructions to install the Pep8:

    pip install pylint
4- Restart Sublime text 3

## How to Commit Changes
Please refer back to this guide if you're not _100% sure_ about the commits.

### Step 0:
Check your branch !! (You should not be on dev or master)

`    git branch`

## When you create a branch in your local repo, use the following command to create and check in to it:

     git checkout -b [branch name] 

### Step 1:
Check VERY carefully the changes you have made

`    git diff`

### Step 2:
Commit one file at a time and include a very open commit message

`    git commit -m "what your changes about" your-path-to-the-file/file.name`

### Step 3:
Check diff again for further changes

`    git diff`

### Step 4:
Follow step 2 & 3 until there're no changes left.

### Step 5:
Again very carefully check your branch !! (Before you push)

`    git branch`

`    git status`


### Step 6:
Run the tests before you push your branch. Continuous integration does run the tests in the background, but it's best to runt hem locally and see the results before pushing them to GitHub.
If you want the test results in a log file, use the following command:

     python manage.py test &> test.log

Only after running tests and making sure you pass, **Push** the branch into YOUR repo.
Before pushing your branch, you need to pull dev and merge it with your existing branch. When you write the command 
     
     git status

it will tell you if your branch is behind "dev" in terms of commits. In order to merge with dev, do the following:

     git pull origin dev

And then merge your branch with dev:

     git merge dev [your branch]
 
If you come accross conflicts in this step, you need to resolve them first. After resolving conflicts, you need to commit all the changes with the follwing command:

     git commit -am “resolve the conflicts message”  

     git push origin [branch name]

If tests DO NOT pass, fix errors and start from Step 1 again.

NOTE: If the branch is created in your local repo and you need to push it into GitHub for the first time, make sure you use the upstream command -u as follows: 

     git push -u origin [branch name]

### Step 7:
Now you know how we use git in LindyPlus, read it one more time from this general tutorial
http://rogerdudler.github.io/git-guide/

### IMPORTANT STEP
You should frequently pull the code and merge changes from the dev branch.
On Windows Git bash, the command is different than Mac :

     git pull origin [branch name]

### Read More About Branching and Merging
https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging

### LindyPlus Git Branch Naming Conventions
Please read the naming conventions we have prepared for consistency. Refer back to that guidelines whenever necessary. (Find the page on the right.)

### IMPORTANT NOTE WHEN CONFLICTS OCCUR:
If you forget to pull the branch before you make changes, you need to merge the conflicts manually. As an example, if the upstream changes views.py and you change views.py, but you don't pull before you make changes, the github commit might fail. Github will ask the user to resolve conflicts manually. Once you resolve conflicts, you need to commit with the following:

     git commit -am "commit definition" [commit file path and name]

 
## How to Use the Shell for querying the DB and writing code correctly:

Install ipython for running the shell. Go to your project folder, turn on the virtual env. and run the following command:

    python manage.py shell

Once the shell is open, you can pull the DB objects and write queries on them. This is recommended before writing backend code. As an example:
   >>> from schools.models import School, SchoolWorkshop, SchoolRegistration

   >>> regs = SchoolRegistration.objects.get()

   >>> regs

## How to Use the Debugger for checking your code:

https://gist.github.com/mono0926/6326015

## How to Use Class Based Views:

https://docs.djangoproject.com/en/2.0/topics/class-based-views/intro/

## New requirements after Schools business related application changes:
There are new modules that needs to be installed. Should these be added to requirements.txt?

    pip install djangorestframework
    pip install django-filter
    pip install django-coreapi