The important configurations of ML Engine are stored in config.ini file.

`### Get the location where the mlengine config.ini is installed`

`pip show mlengine | grep Location `

`cat /<Location>/mlengine/config.ini`

## Change default storage path:

To change the default storage path of training/prediction/model files from /mlengine/RESOURCES, edit following property:

`basePath = ./RESOURCES/`

## Change default port:
Default port where ML Engine runs is 5005
To start the ML Engine on some different port, modify following property in config.ini:

`mlpoa_port = <new_port_number>`

## Enable SSL:

To enable SSL/HTTPS connection to ML Engine, store the certificate(.cer) and key(.key) files in /mlengine/SSL location and modify following properties in config.ini:

`ssl = on`

`mlengine_certificate = <ml_engine_certificate.cer>`

`mlengine_key = <ml_engine_key.key>`


