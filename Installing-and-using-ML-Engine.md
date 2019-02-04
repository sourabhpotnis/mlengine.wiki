## Installing the ML Engine
The source code is currently hosted on GitHub at: [ML Engine](https://github.com/sourabhpotnis/mlengine/)
First install all the dependencies:

    pip install -r requirements.txt 


From PyPI ([pypi](https://pypi.org/))

    pip install mlengine

## Starting the ML Engine
`>>> import mlengine`

`>>> mlengine.run_mlengine()`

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
