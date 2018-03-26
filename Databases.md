## Local
* name - `puzzle-games`
* host - `localhost`
* port - `27017`
## Remote
* names - `staging-puzzle-games`, `test-puzzle-games`, `puzzle-games`
* host - `ds155218.mlab.com`
* port - `55218`
## Managing data
Use `run db <action> <db> <username> <password>` command. You should usually be able to skip credentials with local db. See [`run.cmd`](https://github.com/Karmello/puzzle-games-api/blob/master/run.cmd) Windows batch file for more details.
* to reset db to its initial clean state run:
<pre>run db reset [local|staging|test|prod]</pre>
* to dump db to `C:\mongodump` folder run:
<pre>run db dump [local|staging|test|prod]</pre>
* to load one of the remote db's data into local one run:
<pre>run db import [staging|test|prod]</pre>
* to load local db data into one of the remote ones run:
<pre>run db export [staging|test|prod]</pre>