The important configurations of ML Engine are stored in config.ini file.

`### Get the location where the mlengine config.ini is installed`

`pip show mlengine | grep Location `

`cat /<Location>/mlengine/config.ini`

## Change default storage path:

To change the default storage path of training/prediction/model files from /mlengine/RESOURCES, edit following property:

`basePath = ./RESOURCES/`

## Change default port:

Modify following property in config.ini:

`mlpoa_port = <new_port_number>`

## Enable SSL:

Modify following properties in config.ini:

`ssl = on`

`mlpoa_certificate = ml_engine.cer`

`mlpoa_key = ml_engine.key`


