The shell script testhooks runs from /usr/local/bin on the server where the repos reside.
as a root user you su postgres and run

## USAGE
  sh /usr/local/bin/testhooks -i 0

it takes 3 optional arguments. If running from git.door43.org only -i is needed.
/usr/local/bin was chosen because user postgress cannot access very many directories.