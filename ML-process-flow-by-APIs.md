## Onboarding -> Upload -> Explore -> Training -> Predict

**Model**-  GetModelsList</br>
            TrainModel</br> 
            PredictModel</br>

**Data**- Upload       Explore        Download

**Application**- AddApplication (Level1) Add Key/Region/Product (Level2) GetApplicationsLIst GetKeys/Regions/ProductsList

**Algorithm**-	GetAlgorithmsList


There are 2 types of APIs in ML Engine:</br>
1) Primary (for ML process flow)</br>
2) Metadata (for providing metadata about files and models)</br>

The directory structure of ML Engine is based on 2 levels:</br>
1. Application/Business</br>
2. Region/Sub Business/ Product</br>

During on boarding you need to provide application and region.</br>
Main purpose of this structure is to provide data governance for multiple application/processes getting onboarded to ML engine.