## [WORKFlow-MANAGER](https://github.com/project-anuvaad/anuvaad/tree/master/anuvaad-etl/anuvaad-workflow-mgr)

[WFM-CONTRACT](https://github.com/project-anuvaad/anuvaad/blob/master/anuvaad-etl/anuvaad-workflow-mgr/docs/etl-wf-manager-api-contract.yml)

[WFM-KAFKA-CONTRACT](https://github.com/project-anuvaad/anuvaad/blob/master/anuvaad-etl/anuvaad-workflow-mgr/docs/etl-wf-manager-kafka-contract.yml)

[WFM-CONFIGS](https://github.com/project-anuvaad/anuvaad/blob/master/anuvaad-etl/anuvaad-workflow-mgr/config/etl-wf-manager-config-dev.yml)

WFM is the backbone service of the Anuvaad system, it is a centralized orchestrator which directs the user input through the dataflow pipeline to achieve the desired output. It maintains a record of all the jobs and all the tasks involved in each job. WFM is the SPOC for the clients to retrieve details, status, error reports etc about the jobs executed (sync/async) in the system. Using WFM, we’ve been able to use Anuvaad not just as a Translation platform but also as an OCR platform, Tokenization platform, Sentence Alignment platform for dataset curation.
Every use-case in Anuvaad is defined as a ‘Workflow’ in the WFM, These workflow definitions are in the form of a YAML file, which is read by WFM as an external configuration file. 

## [USER-MANAGEMENT](https://github.com/project-anuvaad/anuvaad/tree/master/anuvaad-api/anuvaad-user-management/user-management)

[USER-MAGAGEMENT-CONTRACT](https://github.com/project-anuvaad/anuvaad/blob/master/anuvaad-api/anuvaad-user-management/user-management/docs/ums_contract.yaml)

This microservice is served with multiple APIs to manage the User and Admin side functionalities in Anuvaad. 

### In Anuvaad All the service are talked through Workflow-manager by respective workflow codes defined for each service and communicating between these service are done by means of Kafka.
Two Main Flows:
1. Translation - Single/Multiple sentence Translation or Document (.pdf , .docx , .pptx) Translation.
2. Digitization - OCR on (.pdf or Images).

# Translation


