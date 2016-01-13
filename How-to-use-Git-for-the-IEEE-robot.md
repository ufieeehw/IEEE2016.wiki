# Please Review
How to write a commit message How to branch and merge These are both important and you will be expected to follow these guides religiously.

Keep in mind that in IEEE, we follow a convention of prepending commits with a topic, like "XMega: Fix callback bug" or "Arm: Implement inverse kinematics". This is extremely important in projects this large.

# Git
So let's say you've written some code, and it's beautiful, and it works. How do you add it to git? What the hell is this git thing the world keeps raving about?

All of the robot-related code (whether it runs on the physical robot or not) lives here https://github.com/ufieeehw/IEEE2016

To add to it, first make a github account and set it up then add an ssh-key (Which is like a...super-password...kind of) and add the ssh key to your account.

Now you'll probably never have to do that again.

To download our repository, (repository meaning "where all of our code lives happily"), start a terminal, and go to your catkin workspace's src directory to do that, type

    cd ~/catkin_ws/src/
then

    git clone git@github.com:ufieeehw/IEEE2016.git
Now you have your very own copy of all of the robot code! You only have to do the above once to set it all up. The info below is what you'll do when you're writing robot code.

Git can do a lot of really complex stuff, but you don't need to worry about all of that. All you need to know how to do for now is how to pull, commit and push.

To see what has been changed by other people on github, do

    git fetch # This gets all of the changes
    git status # This tells you what those changes are, if it says you are 1 or more commits behind master (Master   meaning the repository stored on github), then you have to pull
    git pull # This downloads other people's changes. Always Do this before committing anything!

To add your own changes, do

    git status
    git add (filepath) # Adds the changes that you have made to your next commit. Always be sure to add files on an individual basis
    git commit # Your terminal will become a text editor, write a message explaining what changes you made and then save them. In IEEE, ALWAYS prepend your commit with a topic, like "Arm: Add inverse kinematics"
    git stash
    git pull --rebase
    git stash apply
    git push # Upload your changes to github.

* Commit means "Make a snapshot of the code at this moment and save it." In short, the changes you commit are the ones that will go to github. You can choose which files to commit by doing git add (filename) or git add -A to add everything you've changed.

* Push means "Send all of the commits that I've made to github" so everyone on the team can see it.

* Pull means "Download all the changes from github and apply them to my copy of the code" - importantly, this won't overwrite your work, it will only apply newly made changes. If there is a conflict (Someone edited the same lines of the same file) Git will warn you and ask you to resolve the conflict.

You can see what files you have changed by typing "git status" in the terminal inside of the IEEE2015 folder. If something is "not staged for commit," it won't be included in the commit you make. To include it in the commit, you can do "git add (filename)"

### What to commit:

* Any code you've written for the robot (i.e. testing tools, applications or actual robot control code, throw it all in the repository). This way, everything is backed up, and if something goes wrong, you can go to github and see what changed in every single commit (yours or otherwise) back to the beginning of time.
* Documentation. Try to include a short readme that explains what your code does, if it's not immediately obvious
* Write short commit messages that explain everything you did!

### What not to commit:

* Video files
* Family pictures (Unless your family is the robot)
* Compiled code and executables (Only send the source code)
* Crimes (including but not limited to: Treason, First/Second/Third/Thirteenth degree murder, J Walking)
* DS_Store files

That's all. There's nothing else you need to know. If you mess things up, it's not that hard to fix it, so don't worry too much.