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
* `run db reset [local|staging|test|prod]` - will reset db to its initial clean state
* `run db dump [local|staging|test|prod]` - will dump db to `C:\mongodump` folder
* `run db import [staging|test|prod]` - will load one of the remote db's data into local one
* `run db export [staging|test|prod]` - will load local db data into one of the remote ones