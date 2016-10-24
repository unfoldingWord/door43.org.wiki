# Introduction
When lambda based publishing was implemented, a method was needed to trigger all the existing repos to be published. 
The shell script testhooks runs from /usr/local/bin on the server where the repos reside.

## USAGE
As a root user you su postgres and run

  sh /usr/local/bin/testhooks [--database-name <dbname>] [--host <host>] [-i <interval>]
    Where
      dbname   - which postgres database (shake1)
      host     - target host of webhook (git.door43.org)
      interval - time between triggers (60)

On git.door43.org use:

  sh /usr/local/bin/testhooks -i 0 

The script takes 3 optional arguments. If running from git.door43.org only -i is useful.
/usr/local/bin was chosen because user postgres cannot access very many directories.

