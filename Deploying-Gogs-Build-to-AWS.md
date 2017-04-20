Use gogs-custom/bin/build.sh

To run, type 

  ./build.sh sometag

Then after it is ran you should see a /home/git/releases/sometag and a linux_amd64-sometag.tar.gz

If you make another build, use 1.1.0 as the tag again. I just base it on gitea's release tag

Bruce Spidel [7:23 PM] 
So I am in the gogs-custom repo on my own vm when I run bin/build.sh 1.1.0? (edited)

Richard Mahn
[7:55 PM] 
You need to set the variables at the top for where to put the releases, a directory that already exists.

[7:55] 
That is, need to edit build.sh

[7:56] 
I should make that a parameter

Bruce Spidel [7:57 PM] 
I still do not understand the context for a build. we do it locally then travis puts it in place?

Richard Mahn
[8:00 PM] 
It just makes a tarball of the master branch of our gogs repo with the master branch of gogs-custom as "custom" in the tarball. You will need to go to the releases page on github and 'edit' my 1.1.0 release, delete the current tarball, save the page, edit again and upload the new tarball you made in you local releases dir. (edited)

[8:02] 
Releases on github must be done manually as far as I know

[8:04] 
Travis doesn't do a thing in regards to making a build or a release.