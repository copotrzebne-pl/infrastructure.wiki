## Convox

We use Convox v2 racks (based on ECS).

* [documentation](https://docs.convox.com/getting-started/introduction) - not the best but it's something

### Convox console

Url: https://convox.schibsted.cool/

Authentication is handled by Okta.

### Convox CLI

Follow [instructions](https://docs.convox.com/getting-started/introduction#install-the-convox-cli-and-login) to install and connect CLI. Remember to login to `convox.schibsted.cool`.

Tips:

* `convox info` will display a nice list of available commands
* CLI will use current directory as an app name (if you want to use a different name you have to specify it by adding `--app=app-name`)
* You can also set app and rack names by adding `app` and `rack` files inside a `.convox` directory. Useful when the app name is different than github repository name.

### Debugging

Useful commands:

* `convox rack` - check rack status
* `convox apps info` - check app status
* `convox ps` - list processes running in app container
* `convox ps info <process id>` - check process status
* `convox exec <process id> <command>` - execute command inside a process
* `convox resources` - list resources for an app
You can also login to an app container. To do that execute convox exec <process id> /bin/sh.
To execute commands on a specific app or rack add `--app=app-name` or `--rack=rack-name` to those commands.

To connect to the database:

* run `convox resources`
* copy login and password from the connection string
* setup a connection using `localhost:5432` and credentials from above
* run `convox resources proxy database` - it will create a proxy at `localhost:5432` so make sure you don't have any local db servers running
* connect to the database and do whatever you wanted to do
* make sure to stop proxy process when you're done