Welcome to the fact-extractor-multiple-projects wiki!

# Code management

## Github, Eclipse (with egit), Windows

a. In eclipse (with egit), import -> Git - > Projects from Git ...

b. make edits 

c.1. to commit: right click project name -> Team -> Commit or

c.2. to commit: open "Git Staging" view, add unstaged changes and then commit


## Alternatively, (windows)

a. in gitshell, git clone 

b. open eclipse, import each project

c. make edits

d. go back to gitshell, git add and commit (since commit in eclipse does not work if you follow the previous 3 steps because eclipse doesn't know your git account).

e. next time, in eclipse refresh code first

# Tips of running the code in eclipse

1. don't run directly from "Run as". Instead, look for file named ***.launch, right click "Run as"

2. to keep temporary building files/classes out of github environment, "Default output folder" (such as "bin/target") is set to be external folder. You may encounter an error if the preset external folder does not exist. To configure a new output folder, right click project name -> Java Build Path -> Source -> Default output folder -> Browse ->  Create New Folder -> Advanced -> Link to folder in the file system 
