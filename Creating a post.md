## How to use github for version control 

### Why?
well versin controll gives us a history of all the changes to the website, and tells us who made those changes.
    not only is this importent to insure the website and any other infrastructure that Proteus uses remains functioning, it alows
    us to roll back any changes that are made. 

### So how is this done?
Git lets you save your changes as commits, these commits care like snapshots in time, and you can roll back to a previouse one
    at any time. 

Git also lets you fork or branch off of the main code source to start your own copy, one you can make changes to without 
    affecting the main code used for the website.

    We use this branching function to test out changes and test them out to make sure thay are compatable with the current version 
    and to make sure the live website isn't broken or unavalible becuse of the changes we have made. 

### So, whats the prosess 
it's quite simple 

1. Make a new branch off of the main branch, name it something relevent to your planned changes 
2. make the changes on that branch, run some tests; spell checking, run the website on your local device, see how it looks 
3. commit your changes with a relevent summery (the more frequent the commits the better for tracking what has changed) 
4. make a pull request so your changes can be reviewed, and when thay have been approved, thay are pulled into the main branch
   1. when the changes are pulled in to the main branch github automaticly rebuilds the website and makes it live. 

