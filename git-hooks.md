post-merge

* #!/bin/sh
* echo "post-merge hook begin"
* echo "aim: change permisson of /public and /bootstrap/cache  directory"
* pwd
* chmod 777 -R takeaway/bootstrap/cache/
* chmod 777 -R takeaway/public
* echo "post-merge hook end"