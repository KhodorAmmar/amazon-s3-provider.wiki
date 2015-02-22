Alon Rotem, Sitefinity SDK & Documentation team, 2013/01.   
**[Last update: 2015/02/10]**
 
# Overview

Sitefinity's Amazon S3 Blob Storage Provider is an implementation of a cloud blob storage provider, which stores the binary blob data of Sitefinity's library items on Amazon's Simple Storage Service (S3). This document describes how to use the provider.

Note that only the binary data of the items in a library are stored on the remote blob storage. Sitefinity still manages its logical items by library with their regular meta-data properties (title, description etc) in its own database.

For additional documentation about Sitefinity's Blob storage and Blob storage providers, see Sitefinity's documentation at [this link](http://www.sitefinity.com/documentation/documentationarticles/developers-guide/deep-dive/blob-storage-providers).

For additional information about Amazon's S3 and to obtain the Amazon S3 SDK, please refer to [Amazon S3 website](http://aws.amazon.com/s3/).

For debug (and other) purposes, you may also interact with your Amazon S3 with external clients, such as [CloudBerry's Amazon Explorer for Amazon S3 Free tool](http://www.cloudberrylab.com/free-amazon-s3-explorer-cloudfront-IAM.aspx).

***

#Deleting items from the storage
Note that when Sitefinity's recycle bin feature is enabled, items are first moved to it before they are deleted. Once an item is deleted from the recycle bin will get deleted from the Amazon S3 storage as well.
For more about Sitefinity's recycle bin feature see [Recycle bin](http://docs.sitefinity.com/recycle-bin "Sitefinity documentation").

# Code and Notable Features

* AmazonBlobStorageProvider inherits Sitefinity's CloudBlobStorageProvider class.

* Once the overridden InitializeStorage  method is called, the provider uses values from its configured parameters (see how to set those below) in order to establish the secured connection to the right storage bucket.

* Headers of items which are uploaded by the provider are set to include "x-amz-acl" with its value set to "public-read". The result of this setting is that the items in the storage are publicly accessible (for reading) by everyone who holds the item's URL.

* Sitefinity's Amazon S3 provider points to a specific storage bucket (its name is set on the provider's parameters).  Items which are uploaded to Sitefinity's library are stored in that bucket, under a folder which matches the name of the library.

***

# Getting and Setting Properties (HTTP Headers)
The methods GetProperties and SetProperties are used to set and retrieve information blob item's headers  respectively.
By default (see AmazonBlobStorageProvider.cs) SetProperties is used for storing headers regarding cache-control and content-type. This happens when the object is uploaded to Amazon's S3.
GetProperties can retrieve the information in those headers at any time. Here is an example how it may be invoked:
```c#
IBlobProperties GetBlobPropertiesForDocument(string blobPrviderName, string documentTitle)
{
	BlobStorageManager mgr = BlobStorageManager.GetManager(blobPrviderName);
	IBlobProperties props = null;
	if (mgr.Provider is AmazonBlobStorageProvider)
	{
		LibrariesManager libMan = LibrariesManager.GetManager();
		var doc = libMan.GetDocuments().FirstOrDefault(d => d.Title == documentTitle);
		if (doc != null)
		{
			AmazonBlobStorageProvider amznProv = mgr.Provider as AmazonBlobStorageProvider;
			props = amznProv.GetProperties(new BlobContentLocation(doc));
		}
	}
	return props;
}
```


***


# Using the Sitefinity Amazon S3 Blob Storage Provider in your Sitefinity project

**Add the project to your solution and build the assembly**:

1. The **Telerik.Sitefinity.Amazon** project references 3 Telerik assemblies:   
     •  Telerik.Sitefinity   
     •  Telerik.Sitefinity.Model  
     •  Telerik.OpenAccess  
They should be added as references from files in your current Sitefinity solution's assemblies.
Place the **amazon-s3-provider** folder (containing the **Telerik.Sitefinity.Amazon.csproj** project file) at the root of your Sitefinity website (as a sibling to the **SitefinityWebApp** project). The references will address files in your bin folder.   
![](https://raw.githubusercontent.com/Sitefinity/amazon-s3-provider/master/Screenshots/Folder%20Structure.png)    
If you place the folder elsewhere, you will have to resolve those references manually.  
  
1. Add the Telerik.Sitefinity.Amazon project to your solution and build it.    
 
1. Add the built binary Telerik.Sitefinity.Amazon.dll as a reference to your SitefinityWebApp project.
1. Make sure both Telerik.Sitefinity.Amazon.dll and AWSSDK.dll are copied to the bin folder of your Sitefinity web application.

## Register the provider in Sitefinity's configuration:

1. On Sitefinity's Backend's main menu go to the advanced Settings: *Administration » Settings*, and click *Advanced*.
2. On the tree navigate to *Libraries » Blob storage providers* and click *Create new*.
3. Fill in the Name and Title for your provider.
In the ProviderType field, enter the assembly qualified name of your provider's class.
Click *Save changes*.
4. On the tree, navigate to your newly created provider » *Parameters* and click *Create new*.
In the *Key* field enter **accessKeyId**, in the *Value* field enter your Amazon S3 Access Key.
Click *Save changes*.
5. On the tree navigate again to your newly created provider » *Parameters* and again click *Create new*.
In the *Key* field enter **secretKey**, in the *Value* field enter your Amazon S3 Secret Key.
Click *Save changes*.
6. On the tree navigate again to your newly created provider » *Parameters* and again click *Create new*.
In the *Key* field enter **bucketName**, in the *Value* field enter the name of the Amazon S3 bucket which you wish to associate with this provider.
6. On the tree navigate again to your newly created provider » *Parameters* and again click *Create new*.
In the *Key* field enter **regionEndpoint**, in the *Value* field enter the region endpoint which you wish to associate with this provider.
Click *Save changes*.
7. On the tree navigate again to your newly created provider » *Parameters* and again click *Create new*.
In the *Key* field enter **cloudFrontUrl**, in the *Value* field enter your CloudFront Distribution URL.
Click *Save changes*.

###About the regionEndpoint parameter:
As of version 2 of Amazon's S3 SDK, the **TransferUtility** (used by this project) requires the storage's region endpoint. Thus, in order to get this sample to work, you will need to know your at least one of your storage's region endpoints.
The value of the **regionEndpoint** configuration parameter should be one of the string representation of one of the fields of of the [RegionEndpoint class](http://docs.aws.amazon.com/sdkfornet/latest/apidocs/items/TRegionEndpoint_NET4_5.html "RegionEndpoint"). Namely one of the following textual values:
*APSoutheast1*, *APSoutheast2*, *CNNorth1*, *EUCentral1*, *EUWest1*, *SAEast1*, *USEast1*, *USGovCloudWest1*, *USWest1*, *USWest2*

To learn more about Amazon S3 region endpoints see [Regions and Endpoints](http://docs.aws.amazon.com/general/latest/gr/rande.html#s3_region "Amazon documentation").

![AmazonS3BlobProvider configured](https://raw.githubusercontent.com/Sitefinity/amazon-s3-provider/master/Screenshots/01%20Create%20the%20provider.png)

## Associate a library with Amazon S3 Blob storage:
1. On Sitefinity's Backend's main menu go to one of the library modules: *Content » Images / Videos / Documents & Files*.
2. Click *Manage libraries*.
3. On the *Libraries* grid, choose the library you wish to associate a library with Amazon S3 Blob storage. Expand the *Actions* menu and select *Move to another storage*.

![Move a library to another storage](https://raw.githubusercontent.com/Sitefinity/amazon-s3-provider/master/Screenshots/02%20Associate%20Lib.png)

In the drop-down list, on the dialog which pops up, select your Amazon S3 Blob Provider and click *Move library*.   
![Select AmazonS3BlobProvider for the library's blob storage](https://raw.githubusercontent.com/Sitefinity/amazon-s3-provider/master/Screenshots/03%20Move%20Lib.png)

Now the binary data of items in your selected library will be persisted in Amazon's S3 storage instead of Sitefinity's database.