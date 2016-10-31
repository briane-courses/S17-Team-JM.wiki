 Hello Everyone, So as requested by you guys and since we really needed to use git in our Sofengg project, I made this tutorial. 

So welcome to
# GIT CMD TUTORIAL!

So first things first, here are a couple of reasons of the top of my head why you should learn git:
* Its required for our team to run smoothly(and by sir).
* Once you get the hang of it, it feels like cool #imahacker feel shit. 
* Its easier to track down changes both your team mates and yours. 
* code suddenly isn't working and you don't know what you changed that made it that way? git solves thy problems.
* code is easier to integrate 
* seriously, sobrang cool mag cmd git 
* very useful and valuable skill for work life(both corporate or startup). really. you can put that under technical skills.


okay so to start:
if you haven't already download git
https://git-for-windows.github.io
 download and install. you know you did it right when you type "git" in cmd and this comes out:
[[images/1.png]]


 so yeah, after that clone the team repository
[[images/2.png]]
*note: you can get the link in the "clone or download button from the actual github website team repo.
or this, which i copied from there: https://github.com/SOFENGG-T1AY1617/S17-Team-JM.git

So i cloned it in my drive H: and when i look into my folder i would see this:
[[images/3.png]]

You'll notice that theres only a readme file located there. the reason for this is once we clone the repo, we ONLY get the files from the MAIN branch first.
[[images/4.png]]

so moving on, go to the folder in cmd
[[images/5.png]]

and type **git fetch **

this will 'fetch' the other branches.

then type **git branch -a **
you should see something like this: 
[[images/6.png]]

so the one in green, is your local repo. the ones in red are the remote branches.

so now heres the first cool thing. 
suppose i want to check my work. 
all i have to do is type: git checkout remotes/origin/Dominic


If i look in my folder in the explorer page: 
[[images/7.png]]

It suddenly changes! 
same goes if i want to look at Nicolle's work or anyone else's for that matter: 
[[images/8.png]]

Right, now suppose i made some new code and i want to push to my own branch:
NOTE THAT: _push___ simply mean upload in git terms. 

Okay so moving on, Lets say i made some new code work 

[[images/10.png]]

saved it as sample.jpg

id type in **git status**
 this will come up:
[[images/9.png]]

"untracked" kinda means that there are new files or code that is not present in the git repository. 

so like what the cmd message says, i just need to do: "git add sample.java" and if i type git status again:

[[images/11.png]]

Okay, now SUPPOSE i have some changes to the sample.java file, like i added a new line of code or deleted parts of it. if i use "git status" again this will happen.

[[images/12.png]]

so like what it says, i have modified the file.


so now to commit the changes use:
**git commit -m "Commit message"**

now the files are committed to the head, but not in our repo yet.

so simply use:
**git push origin HEAD:"b"** ----where by is your branch or whatever branch you wanted

in my case i pushed it in "samplebranch" and so if i check the github website: 
[[images/13.png]]


after that if you look at the github website, 
you will something like comapre and pull request.
clicking on it will let you see the changes you made and if there are no conflicts with the master branch, it should be able to say "able to merge."

after that put on in the descriptions the stuff that you did and click "Create pull request."


so yeah, thats the gist of it.
to end, I'm in no way a master of git. i still look for tutorials from time to time. but i hoped this would be good to start things off for you guys. in case this hasn't helped or you need more info, check out the following sites: 


http://rogerdudler.github.io/git-guide/ btw, this is my Main source.

working with remotes:
https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes

pushing local branch to remote:
http://stackoverflow.com/questions/2765421/how-to-push-a-new-local-branch-to-a-remote-git-repository-and-track-it-too