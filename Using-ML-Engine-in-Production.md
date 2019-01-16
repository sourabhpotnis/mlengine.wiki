For running the ML Engine continuously as a background process (On Linux server):

`### Get the location where the mlengine package is installed`

`pip show mlengine | grep Location `

`### Go to the location where  mlengine package is installed`

`cd /<Location>/mlengine`

`### Start the ML Engine application`

`bash start_app.sh`

`### Check status of the ML Engine`

`bash status_app.sh `

`### To stop the ML Engine`

`bash stop_app.sh `

## Suggested Tool set: 
**ML Engine**

**NGINX** – Web server and load balancer for Flask deployment 

**uWSGI** – A highly configurable WSGI server (Web Server Gateway Interface) that allows forking multiple workers to serve multiple requests at a time. 

**Docker** (Optional)– Container engine to automate application development, testing & deployment. 

**Front end** - Web application to be developed where user will load ADS (Analytical Data set), explore data, train models, compare models, deploy and predict the unseen data.

**Database** - Database to store metadata, training and prediction files and prediction output files.

ML Engine will be deployed using nginx and docker that will interact with UI, train & store models and predict the unseen data.

## Connectivity path : 

_UI (e.g.Angular.js) <-> web client/browser <-> the web server (NGINX) <-> the socket <-> uwsgi <-> ML Enginek <-> Python_

