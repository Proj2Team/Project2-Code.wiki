# ** To get all the files from the repository:**

Using terminal (mac) or gitbash (windows), go to the directory on your computer that you want to clone the repository (i.e. Desktop)

Type:

    git clone [directory URL]

Example, for our repository:

    git clone https://github.com/Proj2Team/Project2-Code.git

# ** To push changes to the master repository **

Once you've made the changes to the files and are ready to commit your code to the master copy of the files, use add command to first load your files onto the stage first

Type:

    git add [files you want to commit]

Example, if I'm in the main directory, and I want to commit README.docx and CommonMethods.php in /studentSlide, I would type:

    git add README.docx studentSlide/CommonMethods.php

You can also add all modified and deleted files by typing:

    git add -u

I can check what files I want to commit by typing:

    git status

Once I've decided that I'm ready to commit these files, type:

    git commit -m "[change log message]"

For example:

    git commit -m "Changed CommonMethods.php to link to database"

Now, you can actually push the changes to the master files by typing:

    git push [place coming from] [place I'm pushing to]

For example, if we're pushing from my local desktop to the master branch, I am going to type:

    git push origin master

I can check I successfully did all of this, and more info by checking the log by typing:

    git log

# **To pull the latest files update my local copy**

Type:

    git pull

This updates your files so you are modifying the latest version of the files.