# Introduction
When lambda based publishing was implemented, a method was needed to trigger all the existing repos to be published. 
The shell script testhooks runs from /usr/local/bin on the server where the repos reside.

## USAGE
As a root user you su postgres and run

  sh /usr/local/bin/testhooks -i 0

The script takes 3 optional arguments. If running from git.door43.org only -i is useful.
/usr/local/bin was chosen because user postgres cannot access very many directories.