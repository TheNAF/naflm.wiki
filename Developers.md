# Creating Issues
Creating an Issue before doing any development is a good way to foster discussion and keep commits well-organized. No Issue is too small! Issues can also be used in cases where you aren't certain if there is support for a change - creating an Issue will bring the developers together to focus on a single topic.

1. Try to make separate Issues for different concerns.
1. Check the current Issue list as best you can before creating a new one - there are some commonly found Issues that just haven't been fixed yet.

# Creating Pull Requests
As best you can, try to make your Pull Request description very readable. We're interested in reading about **why** you made a change, not how. If there are any hacks, or points in the code that you weren't sure of, please point them out too!

# Deployments
We're using Travis CI (https://travis-ci.org/TheNAF/naflm) to automatically deploy committed code to http://thenafdev.obblm.com/. This will run almost immediately after commit, but it give some time before checking. 

We should be doing full deployments to http://thenaf.obblm.com/ when we're comfortable with the code. There isn't, and should not be, an automatic deployment here.

# Database
There is a "hidden" file called `upgrade.php` in the root of your installation. If you navigate to this file, it will give you some options on how to upgrade your database to the latest version. This isn't done automatically!