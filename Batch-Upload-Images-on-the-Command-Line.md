Please note: 1) There are other ways to do this, but I find this to be the easiest for me (Laura). 2) You need to have "collaborator" status in order to perform this task 
### In Zooniverse
1) Go to our project [here](https://www.zooniverse.org/projects/judaicadh/scribes-of-the-cairo-geniza)
2) Sign in to Zooniverse using the "sign in" option in the upper right-hand corner 
3) You should still be on the same page from step one. If not, click on the link [here](https://www.zooniverse.org/projects/judaicadh/scribes-of-the-cairo-geniza) to navigate back. 
4) In the lower menu bar, adjacent to "Recents," click "Lab" 
5) Now you should see a page with a left-hand menu bar. In this left-hand menu bar, click "Subject Sets."  
6) At the bottom of the page click on the button "New Subject Set"
7) Great! You've created a new subject set. It doesn't contain any subjects yet. 
8) Rename the subject set by clicking on the text field labeled "name" and typing in the appropriate name for the specific subject set. I suggest you be fairly specific. 
9) When you create at subject set, the top of the page will contain the title of the subject set and the number. If you close the subject set window (you can) you'll want to write this number down somewhere to use for the task below. 

### On the Command Line
1) Before you begin, **follow** the [installation instructions](https://github.com/zooniverse/panoptes-cli#installation) for Panoptes. You'll need Python and Pip both installed
2) Once you have Panoptes, Python, and Pip installled, open a new terminal and cd into the folder that contains your images as well as your manifest.csv (the csv that links the images in this folder with their metadata). 
3) Run this command and put in the credentials for username and password for the Zooniverse account.
```
panoptes configure

username []:

password []:

endpoint [https://www.zooniverse.org]:
```

3)  Run a command such as `panoptes subject-set upload-subjects -m image/jpeg 28014 manifest.csv` 
     * -m image/jpeg - images were in jpeg format, otherwise defaults to png
     * 28014 - subject set number/id was (see number 9 from above) 
     * manifest.csv - the spreadsheet connecting the images in the file to their metadata 
4) You will see if images start to upload becaise and you should see an estimated time until completion as well as a percentage complete in the command line. 