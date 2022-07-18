## [WORKFlow-MANAGER](https://github.com/project-anuvaad/anuvaad/tree/master/anuvaad-etl/anuvaad-workflow-mgr)

[WFM-CONTRACT](https://github.com/project-anuvaad/anuvaad/blob/master/anuvaad-etl/anuvaad-workflow-mgr/docs/etl-wf-manager-api-contract.yml)

[WFM-KAFKA-CONTRACT](https://github.com/project-anuvaad/anuvaad/blob/master/anuvaad-etl/anuvaad-workflow-mgr/docs/etl-wf-manager-kafka-contract.yml)

[WFM-CONFIGS](https://github.com/project-anuvaad/anuvaad/blob/master/anuvaad-etl/anuvaad-workflow-mgr/config/etl-wf-manager-config-dev.yml)

WFM is the backbone service of the Anuvaad system, it is a centralized orchestrator which directs the user input through the dataflow pipeline to achieve the desired output. It maintains a record of all the jobs and all the tasks involved in each job. WFM is the SPOC for the clients to retrieve details, status, error reports etc about the jobs executed (sync/async) in the system. Using WFM, we’ve been able to use Anuvaad not just as a Translation platform but also as an OCR platform, Tokenization platform, Sentence Alignment platform for dataset curation.
Every use-case in Anuvaad is defined as a ‘Workflow’ in the WFM, These workflow definitions are in the form of a YAML file, which is read by WFM as an external configuration file. 

## [USER-MANAGEMENT](https://github.com/project-anuvaad/anuvaad/tree/master/anuvaad-api/anuvaad-user-management/user-management)

[USER-MAGAGEMENT-CONTRACT](https://github.com/project-anuvaad/anuvaad/blob/master/anuvaad-api/anuvaad-user-management/user-management/docs/ums_contract.yaml)

This microservice is served with multiple APIs to manage the User and Admin side functionalities in Anuvaad. 

### In Anuvaad All the service are talked through Workflow-manager by respective workflow configs defined for each service and communicating between these service are done by means of Kafka.
Two Main Flows:
1. Translation - Single/Multiple sentence Translation or Document (.pdf , .docx , .pptx) Translation.
2. Digitization - OCR on (.pdf or Images).

# Translation
## [FILE-UPLOADER](https://github.com/project-anuvaad/anuvaad/tree/master/anuvaad-etl/anuvaad-extractor/file-uploader)
[FILE-UPLOADER-CONTRACT](https://github.com/project-anuvaad/anuvaad/blob/master/anuvaad-etl/anuvaad-extractor/file-uploader/docs/file-handler-api-contract.yml)

The User Uploads the file and in return the file will be stored in the samba share for further api's to access them.

## [FILE-CONVERTER](https://github.com/project-anuvaad/anuvaad/tree/master/anuvaad-etl/anuvaad-extractor/file-converter)
[FILE-CONVERTER-CONTRACT](https://github.com/project-anuvaad/anuvaad/blob/master/anuvaad-etl/anuvaad-extractor/file-converter/docs/pdf-converter-api-contract.yml)

This micro service, which in turn is a Kafka consumer service, consumes the input files and converts them into PDF. Best results are obtained only for the file formats supported by Libreoffice. 

### If Document format is .pdf then Block-merger will be used for OCR on the document.
## [BLOCK-MERGER](https://github.com/project-anuvaad/anuvaad/tree/master/anuvaad-etl/anuvaad-extractor/block-merger)
[BLOCK-MERGER-CONTRACT](https://github.com/project-anuvaad/anuvaad/blob/master/anuvaad-etl/anuvaad-extractor/block-merger/docs/block-merger-api-contarct.yml)

### If Document format is .docx or .pptx then File-Translator service will be used.
## [FILE-TRANSLATOR](https://github.com/project-anuvaad/anuvaad/tree/master/anuvaad-etl/anuvaad-extractor/file_translator)
This microservice is served with multiple APIs to transform the data in the file to form JSON file and download the translated files of type docx, pptx, and html. 



