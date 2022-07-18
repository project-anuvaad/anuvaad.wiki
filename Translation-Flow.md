# Zuul -Service

Zuul is an edge service that proxies requests to multiple backing services. It provides a unified “front door” to your system, which allows a browser, mobile app, or other user interface to consume services from multiple hosts without managing cross-origin resource sharing (CORS) and authentication for each one.

Zuul in Anuvaad is a config driven implementation where APIs, Roles, Role Actions are read by Zuul through a file stored in a remote repository.

Configs can be found here -> [Zuul configs](https://github.com/project-anuvaad/anuvaad/tree/master/anuvaad-api/anuvaad-zuul-api-gw/dev-configs)

Source code -> [Zuul service -source code](https://github.com/project-anuvaad/anuvaad/tree/master/anuvaad-api/anuvaad-zuul-api-gw)



# User Management -Service

This microservice is served with multiple APIs to manage the User and Admin side functionalities in Anuvaad. 

[Api contract](https://github.com/project-anuvaad/anuvaad/blob/user-management_feature/anuvaad-api/anuvaad-user-management/user-management/docs/ums_contract.yaml)





# Content Handler -Service

This microservice is served with multiple APIs to handle and retrieve back the contents (final result) of files translated in the Anuvaad system. 

Api Contract : <https://github.com/project-anuvaad/anuvaad/blob/develop/anuvaad-etl/anuvaad-extractor/content-handler/docs/content-handler-api-contract.yml>

Source Code : Content Handler is a REST API service written and developed in Python(Python 3.7)  with the Flask (Flask1.1.2) framework.

<https://github.com/project-anuvaad/anuvaad/tree/develop/anuvaad-etl/anuvaad-extractor/content-handler>

**_File Content Modules_**

`SaveFileContent` : API to save translated documents, the json request object is generated from block-merger and later updated by tokenizer and translator. This API is being used internally.

`GetFileContent` :API to fetch back the documents, the response object would be an array of pages.

`UpdateFileContent` :To update the block content; triggered on split, merge, re-translate operations.

`SaveFileContentReferences`:Internal API to store s3 link references to translated documents ( on docx flow).

`GetFileContentReferences` :API to fetch back the s3 link for docx files.

`SaveSentence` : API to store user translations. 

`FetchSentence` : Bulk API to fetch back sentences.

`SentenceStatistics` : Returns the statistics [Bleu score, sentence/word count, average time spent] for the translated document.

`GetUserTranslatedSentence` : API to fetch back the user translations. Used on “Sentence Memory” feature. Used internally.

___Dictionary/Word Modules___

`UpsertWord` : API to insert words in the dictionary. RBAC enabled for ADMIN alone.

`GetWord` : API to get back word translations.








