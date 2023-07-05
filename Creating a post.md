# How to use GitHub for version control

## Why?

Well version control gives us a history of all the changes to the website, and tells us who made those changes.
Not only is this important to insure the website and any other infrastructure that Proteus uses remains functioning, it allows us to roll back any changes that are made.

## So how is this done?

Git lets you save your changes as commits, these commits care like snapshots in time, and you can roll back to a previous one
at any time.

Git also lets you fork or branch off of the main code source to start your own copy, one you can make changes to without
affecting the main code used for the website.

We use this branching function to test out changes and test them out to make sure they are compatible with the current version
and to make sure the live website isn't broken or unavailable because of the changes we have made.

## So, what's the process

it's quite simple

1. Make a new branch off of the main branch, name it something relevant to your planned changes
2. make the changes on that branch, run some tests; spell checking, run the website on your local device, see how it looks
3. commit your changes with a relevant summery (the more frequent the commits the better for tracking what has changed)
4. make a pull request, so your changes can be reviewed, and when they have been approved, they are pulled into the main branch
   1. when the changes are pulled in to the main branch GitHub automatically rebuilds the website and makes it live.
