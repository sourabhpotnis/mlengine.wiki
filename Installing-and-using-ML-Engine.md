## Installing the ML Engine
The source code is currently hosted on GitHub at: [ML Engine](https://github.com/sourabhpotnis/mlengine/)

From PyPI ([pypi](https://pypi.org/))

    pip install mlengine

## Starting the ML Engine
`>>> import MLPOA`

`>>> MLPOA.run_mlengine()`

For running the ML Engine continuously as a background process (On Linux server):
 
	### Get the location where the mlengine package is installed
	pip show mlengine | grep Location 
	### Go to the location where  mlengine package is installed
   	cd /<Location>/mlengine
	### Start the ML Engine application
   	bash start_app.sh
   	### Check status of the ML Engine
	bash status_app.sh 
	### To stop the ML Engine
	bash stop_app.sh 

This will start the Swagger application at: http://server_name:5005/ or http://localhost:5005/

## Using ML Engine in Production </br>
**Suggested Tool set:**</br>
_**Anaconda Python**_	– Numpy, Pandas, ScikitLearn, etc. to train and predict models</br> 
_**Flask**_		– Micro web framework for building and serving RESTful APIs</br>
_**NGINX**_		– Web server and load balancer for Flask deployment</br> 
_**uWSGI**_	        – A highly configurable WSGI server (Web Server Gateway Interface) that allows forking multiple workers to serve multiple requests at a time.</br>
_**Docker**_	        – Container engine to automate application development, testing & deployment.</br> 
**_Swagger_**		–  Framework of API developer tools</br>
_**Sickit Learn**_ 	– Machine learning framework in Python</br> 
_**Pandas, Numpy**_	- For data manupulation</br>

ML Engine will be deployed using nginx and docker that will interact with UI, train & store models and predict the unseen data.

Front end: 
Web application to be developed where user will load ADS (Analytical Data set), explore data, train models, compare models, deploy and predict the unseen data.

Database:
Database to store metadata, training and prediction files and prediction output files.

Connectivity path :
UI (e.g.Angular.js) <-> web client/browser <-> the web server (NGINX) <-> the socket <-> uwsgi <-> Flask <-> Python
