## User Types
Following user types are understood by hurtrade (case sensitive)

|Type|Description|
|--|--|
|service | used by backend services to connect to message broker |
|admin | super user account that can do everything |
|dealer | the back office user |
|trader | end user that trades commodities |


## Adding new users
As the project is still in development users have to be added directly to the database tables. 

After starting the services as defined in [Running HurTrade](https://github.com/faisalthaheem/hurtrade/wiki/Running-HurTrade) navigate to http://localhost:8888 in your browser, you will see the pgadmin window

![pgAdmin login page](https://rawcdn.githack.com/faisalthaheem/hurtrade/6bd46e4270a8ae6667cb7b3bc9e25213f45893da/docs/imgs/pgadmin-login.png)

The credentials to login to pgAdmin web interface are as follows
Login with the following credentials
|Type|Description|
|--|--|
|username | u@u.c |
|password | admin |


After logging in following screen will be visible and a new connection to the hurtrade pgsql instance needs to be defined, click on create server on the dashboard and give it an appropriate name
![Adding new connection](https://rawcdn.githack.com/faisalthaheem/hurtrade/6bd46e4270a8ae6667cb7b3bc9e25213f45893da/docs/imgs/pgadmin-create-server-1.png)

Then, click on Connection and fill in as shown below
![connection properties](https://rawcdn.githack.com/faisalthaheem/hurtrade/6bd46e4270a8ae6667cb7b3bc9e25213f45893da/docs/imgs/pgadmin-create-server-2.png)

Use the following credentials to connect to the pgsql db
|Type|Description|
|--|--|
|username | postgres |
|password | faisal123 |


Once the connection has been defined the tree view on the left will reflect to show the database contents

![enter image description here](https://rawcdn.githack.com/faisalthaheem/hurtrade/6bd46e4270a8ae6667cb7b3bc9e25213f45893da/docs/imgs/pgadmin-after-connection-to-db.png)

Finally, open the "users" table by navigating to it as shown above in the tree view  on the left and create a new user as shown below. Consider copying the appropriate existing user and changing the username and password fields, dont' forget to assign a new unique id, the "useruuid" has to be a guid, please use a service such as [this](https://www.uuidgenerator.net/) to generate one.

![new user entry](https://rawcdn.githack.com/faisalthaheem/hurtrade/6bd46e4270a8ae6667cb7b3bc9e25213f45893da/docs/imgs/pgadmin-new-user-entry.png)

Once done, click the save changes button on the grid to persist the information to the database.
![save changes button](https://rawcdn.githack.com/faisalthaheem/hurtrade/6bd46e4270a8ae6667cb7b3bc9e25213f45893da/docs/imgs/pgadmin-save-changes.png)

Finally, for the trader to being trading, commodities have to be linked against the user id, please do so in the "commodities_users" table

## Restarting the service
Final step is to restart the service to let it pick up the new user account, this will be an automatic step once the project is completed, however for now this must be done through the shell

Issue the following command on the shell

docker ps -a

This will output the currently running containers
```
    CONTAINER ID        IMAGE                                      COMMAND                  CREATED             STATUS              PORTS                                                                                        NAMES
3345d7f89657        faisalthaheem/hurtrade-coin-gecko:latest   "sh -c 'java -jar /c…"   28 minutes ago      Up 28 minutes                                                                                                    hurtradedocker_coingecko_1
4d743a74b59e        faisalthaheem/hurtrade-hurcpu:latest       "sh -c 'java -jar /c…"   28 minutes ago      Up 28 minutes                                                                                                    hurtradedocker_hurcpu_1
```
Issue the following command to pick up the changes - notice the first 4 digits for the container called `faisalthaheem/hurtrade-hurcpu:latest`
```
docker restart 4d74
```

That's it, you should now be able to login with your new username and password and trade on all the allowed commodities.