TODO: add description

## For the POC with Confluence and Langchain:
 
For https://github.com/vmware/versatile-data-kit/tree/main/examples/confluence-data-retrieval-example there are two easy ways to mimic the thing we want to achieve with this initiative: 
1. Using the "when" value in metadata



TODO: add the ideas

## Tools that can be useful for further development

* One of the tools found that can be used is the **Atlassian Python API** : 

The Atlassian Python API provides a way to interact programmatically with Atlassian services like Jira, Confluence, Bitbucket, Service Desk, and Xray. It offers modules for each service, allowing users to perform various actions such as managing issues, projects, users, groups, and more. The API supports different authentication methods including OAuth, Kerberos, cookie file, and Personal Access Token. For more information and specific details, you can visit the [Atlassian Python API documentation](https://atlassian-python-api.readthedocs.io/index.html).

### Specifically for Confluence:
 The Confluence section of the Atlassian Python API offers functionalities for interacting with Confluence, a content collaboration tool. Through this API, users can manage Confluence data, including pages, blogs, comments, spaces, and attachments. It enables operations such as creating, updating, deleting, and retrieving various content types. The API also supports advanced features like searching for content using CQL (Confluence Query Language) and handling page history and versions. 
 
To learn more about CQL refer to: 
https://developer.atlassian.com/server/confluence/cql-field-reference/

#### Tracking: 
* Deleted Confluence pages:

The Atlassian Python API does not directly provide a feature for tracking deleted files in Confluence. In Confluence, once a page or attachment is deleted, it's typically not easily traceable through the standard API. However, there might be indirect ways to monitor deletions.

* Updated Confluence pages:

You can use this API to retrieve information about recently updated content, such as pages and attachments. It supports methods to fetch a list of content that has been updated within a specified time frame. 

Note: Another idea here is to directly use Langchain since it uses this API as well. However, with Langchain we cannot make use of CQL.