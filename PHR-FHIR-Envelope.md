All data that you want to transfer, should be in a FHIR Bundle. A Bundle is a means of packaging multiple information of multiple types - either as disparate *Collection* or as *Document*. The entire bundle is referred as data "content". 
* Note the content itself must be encrypted. Please refer to the [API documentation](https://ncg-dev.projecteka.in/hiu-api/index.html#/data_notification/post_data_notification) of how data should be sent over HTTPS. For encryption of the "content" or "bundle", you should refer to the API and Diffie-Hellman key exchange documentation. 
* The relevant sections only focuses on the packaging information in FHIR resources' format. 

### The basic Bundle 
```
{
    "resourceType": "Bundle",
    "id": "fe13172d-107f-4004-8d01-ebcc9c2485cb",
    "type": "collection",
    "entry": [
        {
            "fullUrl": "urn:uuid:8789a6c5-c139-4a06-bc4d-7c6ec822fe36",
            "resource": {
                "resourceType": "Media",
                "id": "8789a6c5-c139-4a06-bc4d-7c6ec822fe36",
                ....
            }
        },
        {
            "fullUrl": "urn:uuid:12d593df-dece-4a74-8bd9-b89ee769e316",
            "resource": {
                "resourceType": "Observation",
                "id": "12d593df-dece-4a74-8bd9-b89ee769e316",
                ....
            }
        }, 
        .... 
    ]
}
```

The above is the basic structure of a FHIR Bundle. 
* *resourceType* - must be *Bundle*
* id - must be unique for each bundle that you want to send. 
* type - must be "collection" or "document". Collection is meant for assembling disparate resources together,while document is meant for contextual grouping of information. We will explain Bundle type "document" in detail later. 
* entry - is an array of FHIR resources. As of now, the reference HIU service supports 5 top level resources like "Media", "Observation", "Condition", "MedicationRequest" & "DiagnosticReport". 
    * Notice each entry's fullUrl: prefixed with *urn:uuid*, followed by the <uuid>, which is also the "id" of resource. In FHIR specification, this need not be so, but we expect in the format mentioned. (Also as fallback in the HIU User interface, in case we can not resolve the dependencies using the resource id)


Lets proceed with the first resource type. 
### Media Resource
The most basic type of Resource that can contain Health Information is *Media*. A media resource, can contain any attachment - usually inline (preferred). The attachments can be any file - PDF, WORD, JPEG, PNG, MPEG etc

For complete details on FHIR Media Resource, please refer to the the FHIR documentation website. 
For example of Media resource within the reference stack, please see here. 
