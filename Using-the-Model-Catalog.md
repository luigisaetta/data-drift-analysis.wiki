After you have trained your model, you should save it in the **OCI Model Catalog**.

You can save the model, together with a set of metadata, using ADS code. The best approach is to use the [Model Serialization Framework](https://docs.oracle.com/en-us/iaas/tools/ads-sdk/latest/user_guide/model_serialization/index.html)

For **Data Drift Analysis**, you should save the dataset that has been used for the training of the model (that has been splitted in tran/validation/test). We're calling it as the "**reference dataset**".

If this dataset has been stored in a bucket of the Object Storage, it is identified by a url like: 
```
oci://drift_input@frqap2zhtzbe/reference.csv

oci://<bucket name>@<namespace>/file_name
```
One idea, that I have explored in this repository, is to save this url as a metadata, together with the Model.

I have used as KEY:
```
"reference dataset"
```
in the section
```
Model Taxonomy -> Custom model attributes-> Training and Validation Datasets
```

The function get_reference_dataset_url() take as input the model OCID and returns the value of the url.

