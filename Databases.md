## Local
* name - `puzzle-games`
* host - `localhost`
* port - `27017`
## Remote
* names - `staging-puzzle-games`, `test-puzzle-games`, `puzzle-games`
* host - `ds155218.mlab.com`
* port - `55218`
## Managing data
See [`run.cmd`](https://github.com/Karmello/puzzle-games-api/blob/master/run.cmd) Windows batch file.
* `run db <command> <db> <username> <password>` - command signature
* `run db import [staging|test|prod]` - will load one of the remote db's data into local db
* `run db export [staging|test|prod]` - will load local db data into one of the remote dbs
* `run db reset [staging|test|prod|local]` - will reset one of dbs to its initial clean state
* you should usually be able to skip credentials with local db