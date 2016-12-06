Currently, to deploy to the server, SSH into the server (see [Connecting to AWS Linux Instance](https://github.com/CS450-ECE461/fall2016-group1-userportal/wiki/Connect-to-AWS-Linux-Instance)) 
then `cd` into the `fall2016-group1-userportal` folder in the home `~` directory and run `git pull` to update the master branch.

The app can be started on port `5001` by running `forever start app` in `~/fall2016-group1-userportal`.

The app can be stopped by running `forever stopall` anywhere.