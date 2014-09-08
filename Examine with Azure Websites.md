#Using Examine on Azure Websites (WAWS)

*NOTE: If you are using Azure VMs (not WAWS), then Examine/Lucene will work like any other server.*

First, in order to support Lucene on WAWS you need to know that WAWS using a shared centralized storage setup which means that when you read/write files it's not reading/writing directly to the local storage of the web server. This means you can run into latency issues if you have an active index.

There's essentially three options to overcome this:

* Deal with the latency issues - perhaps it won't affect you too much
* Use the Lucene AzureDirectory (https://azuredirectory.codeplex.com/) to store your index data
* Use a proof of concept library to ensure that the Lucene indexes are copied to local storage for reading: https://github.com/Shandem/UmbracoExamine.TempStorage

## Using AzureDirectory

In order to support AzureDirectory, you must have a Azure blob storage account and then you'll need to get the Azure Examine binaries - You'll have to build these from the source, if you are using Umbraco then you'll also need to the UmbracoExamine.Azure binaries which you'll need to build from the Umbraco source repo (https://github.com/umbraco/Umbraco-CMS/).

Now its time to start configuring your app to run on Azure. First, you'll need to add an appSetting to your web.config:

```xml
<add key="blobStorage" value="DefaultEndpointsProtocol=http;AccountName=YOURACCOUNTNAME;AccountKey=YOURACCOUNTKEY"/>
```

If you don't want to register this value in your web.config, you should be able to add this setting with this same key to your Azure settings. Also note that DefaultEndpointsProtocol above can be either 'http' or 'https'

This next configuration change is highly recommended since when testing in Azure once in a while Lucene file locks would occur during rebuild so it is recommended to disable rebuilding the indexes on start-up if they don't exist:

```xml
<Examine RebuildOnAppStart="false">
```

Next we need to configure your index and search providers. This involves changing the 'type' attribute of your Indexers and Searchers to use the correct Azure Examine provider.  Use the conversion below to determine the type of provider you'll need:

| Non-Azure provider | Azure provider |
|--------------------|----------------|
| Examine.LuceneEngine.Providers.SimpleDataIndexer | Examine.Azure.SimpleAzureLuceneIndexer | 
| UmbracoExamine.UmbracoContentIndexer | UmbracoExamine.Azure.AzureContentIndexer |
| UmbracoExamine.UmbracoMemberIndexer | UmbracoExamine.Azure.AzureMemberIndexer |
| UmbracoExamine.PDF.PDFIndexer | UmbracoExamine.PDF.Azure.AzurePDFIndexer |
| UmbracoExamine.UmbracoExamineSearcher | UmbracoExamine.Azure.AzureSearcher |

Lastly, you'll need to update your Examine Index config to change the location of your Index Sets. Change your 'IndexPath' to just be an alphanumeric string name such as "MyIndex", this will create a blog storage catalogue with this name to store you index in.

If you've created your own custom provider and want it to work with Azure, you will need to create a new Azure aware custom provider. This doesn't require much code and utilizes an AzureDirectory object for the LuceneDirectory used to index and search. For examples on how to do this, please get the source code for Examine and see how the above Azure providers have been created.



