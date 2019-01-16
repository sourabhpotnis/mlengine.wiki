As per standards, ML Engine follows the following flow for end to end model creation and deployment:

**Onboarding -> Upload -> Explore -> Training -> Predict**


There are 2 types of APIs in ML Engine:</br>
1) Primary (for ML process flow)</br>
2) Metadata (for providing metadata about files and models)</br>

**Model**-  1. GetModelsList    2. TrainModel      3. PredictModel

**Data**-  1. Upload       2. Explore        3. Download

**Application**- 1. AddApplication (Level1)   2. Add Key/Region/Product (Level2)    3. GetApplicationsLIst 4. GetKeys/Regions/ProductsList

**Algorithm**-	GetAlgorithmsList


The directory structure of each newly onboarded project in ML Engine is managed and organised at 2 levels:</br>
1. Application/Business</br>
2. Region/Sub Business/ Product</br>

During on boarding you need to provide application and region.</br>
Main purpose of this structure is to provide data governance for multiple application/processes getting onboarded to ML engine.