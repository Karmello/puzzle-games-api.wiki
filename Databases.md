## Local
* name - `puzzle-games`
* host - `localhost`
* port - `27017`
## Remote ([mLab](https://mlab.com))
* names - `staging-puzzle-games`, `puzzle-games`
* host - `ds155218.mlab.com`
* port - `55218`
## Managing data
Use `run db <action> <db> <username> <password>` command. You should usually be able to skip credentials with local db. See [`run.cmd`](https://github.com/Karmello/puzzle-games-api/blob/master/run.cmd) Windows batch file for more details.
* to reset db to its initial clean state:
<pre>run db reset [local|staging|prod]</pre>
* to dump db to `C:\mongodump` folder:
<pre>run db dump [local|staging|prod]</pre>
* to load one of the remote db's data into local one:
<pre>run db import [staging|prod]</pre>
* to load local db data into one of the remote ones:
<pre>run db export [staging|prod]</pre>