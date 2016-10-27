So github is a webservice that allows you to create remote repositories for a program called git.

# Wait, what's git?
Good question! Git is a **version control** application. Its goal is simply to keep track of all of the different versions of all the different files in the project. This is for a number of reasons. For instance, if something breaks, we can revert that change and go back to a version that works. And we can also see who changed what, when and why.

# So how do you use it?
Git is an interesting program. There's 4 commands that I'll talk about because those are the only ones I know how to use and it seems to be working out fine so far with them.

## First off, set it up!
Git will want to know who you are when you are uploading stuff. The way to tell it this is simple.

`git config --global user.name "YOUR NAME"` will set your name to YOUR NAME. Use your actual name and not your username, even though it's called user.name.

`git config --global user.email "email@example.com"` will set your email address to that one to your left. Use the one you signed up to github for, because that's how they determine whether you have access to this project or not.

## Clone - clone a repository
`git clone http://example.com/`  will make a copy of the repository located at example.com and  put it in the *current directory*. So if you run the command while on the desktop and for this project's repo, you will get a folder called CSCE-121-Team-22 on your desktop. And inside are all the files and folders located on github, updated to the latest version. Put it in a place you didn't want? Don't worry, you can move it somewhere else with the `mv` command, or just delete it and clone it again in another place.

So to get the actual url you need, go to the code tab of this repo, and at the right side above the file listing there's a green button labeled "Clone or download". Click it and it'll give you the link you need to use in the command.

## Add - mark a file as uploadable
`git add example.cpp` will mark example.cpp as a file that you want to upload to github at some point. This is useful for if you are making a test file that doesn't need to be in the repository, you can just not mark it and the next time you upload your files (called a push, more on that later) it will leave it alone. However if you don't have any files you don't want pushed just go down to the next command

## Commit - prepare your changes to be put online
`git commit` takes the files you've marked as something you want to push and pushes them to...nowhere. What's the point of this? Well, every time you push a commit to github everyone else sees your work as the newest version, and therefore the correct one. So if you've made some significant changes but you broke something, it might be wise to make a commit now, fix it, and make a second commit once it's fixed. Then when you push the changes both commits will show up, but you won't have broken everything for everyone else.

Now then, there's some flags with this one. Flags are what those -l -c -std=c++17 things are, don't let anyone else tell you otherwise.

`git commit -a` will mark everything that's changed since the last commit and will include it in the new commit. Useful if you're lazy.

`git commit -m "This is a message"` is a mandatory flag that you **must** have or git will open a screwed up vim window that doesn't even really work to make you type in one. Every commit has to have a message associated with it. If you've edit a wiki before you know the deal. In fact below this very textarea I'm typing in there's an input for "Write a small message here explaining this change. (Optional)". But you have to include one for git to work, because otherwise we have no clue what you did in your commit without looking into every file you've changed.

`git commit -S` if you happen to have a GPG/PGP keypair then you can sign your commits with this flag and it'll show up as verified on github. The verified seal is nice and green, and makes me feel happy when I see it. Anyways.

You can combine these flags. So I tend to commit with `git commit -S -a -m "I did something important in this commit."` and you can do similar.
## Push - put the files online!
You've made it through my rant! Congratulations. My writing style is a little sporadic, so I apologize about the pain you must have went through to read like 5 paragraphs of it. Anyways, this is the cool command.

`git push` is all you need to type, and it will prompt you for your username and password. After that, it uploads all your commits to this repository. Now if only this was the only command you had to use...though this way it's more controllable I suppose.
# Anything else?
Nope, that's it.