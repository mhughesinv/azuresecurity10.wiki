### Require only private access to blob containers 


You can enable anonymous, public read access to a container and its blobs in Azure Blob storage. By doing so, you can grant read-only access to these resources without sharing your account key, and without requiring a shared access signature (SAS). By default, a container and any blobs within it may be accessed only by a user that has been given appropriate permissions. To grant anonymous users read access to a container and its blobs, you can set the container public access level. When you grant public access to a container, then anonymous users can read blobs within a publicly accessible container without authorizing the request.


1.  Go to **Storage Accounts**.
3.  For the storage account, select **Containers** under **Blob Service**.
1.  Click **+ Container**.
1.  Give the container the name **blobsectest** and click **OK**.

4.  Ensure that Public access level to Private.

![](https://github.com/mhughesinv/azuresecurity10/blob/master/ig/anonstorage.png)