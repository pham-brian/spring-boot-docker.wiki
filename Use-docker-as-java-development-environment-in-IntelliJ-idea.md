To set up Docker as Java development environment in IntelliJ, follow these steps below to set up:
### Install Docker plugin in IntelliJ
* Open the Settings / Preferences dialog (e.g. Ctrl+Alt+S) and go to Plugins tab , select `Install JetBrains plugin ... ` button
* Search `Docker integration` plugin and install
* IntelliJ will restart to update plugin

![Docker plugin](https://github.com/pham-brian/images/blob/master/Install%20docker%20plugin.png)

### Set up with local docker
In case you have Docker in your local, follow these step to set up in IntelliJ IDEA
* Open the Settings / Preferences dialog (e.g. Ctrl+Alt+S) and go to `Build, Execution, Deployment` tab
* Create new Docker connection with TCP socket point to your docker local "tcp://localhost:2375"