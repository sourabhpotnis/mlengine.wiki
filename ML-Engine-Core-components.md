Following are the core components of ML Engine:


**API**- Flask based APIs

**Metadata manager**- Directory structure maintained for Data Goveranance. Adviced to create own metadata store in a database 

**UI** - Swagger UI to access the APIs. Advised to create own UI to access the APIs 

**Infra**- To be deployed on a UNIX box

**Database**- To store the training and prediction files in a database to be accessed by UI

**ML Model** - Machine Learning model created using Sickit-Learn