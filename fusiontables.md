# Google Fusion Tables

[Google Fusion Tables](https://support.google.com/fusiontables/?hl=en#topic=1652595) (shortened as Fusion Tables) is a web app developed by Google in 2009. It's an online data sheet tool for data management, visualization and sharing, and interaction with other google applications. Fusion Tables has two interfaces:
* The Graphic Interface for Web Users
* The API for Programmers


## For Web Users:

You can have a basic ideas about Fusion Tables Here: [Help Page for Fusion Tables](https://support.google.com/fusiontables/?hl=en#topic=1652595).

Basically, Fusion Tables allows you to:
* Find public data
* Import your own data(CSV, KML, ODS, XLS, or Google Spreadsheets)
* Manage your data
* Visualize your data
* Merge two tables
* Share your data

To Find Public Data, go to [Fusion Tables Public Data](https://research.google.com/tables?corpus=fusion&hl=en).
Example: [Starbucks Locations](https://www.google.com/fusiontables/DataSource?docid=1D4kfAMzX3FME8MkR9rVhd9rJ9gKEP00XZqiyQCc#rows:id=1)

### Creating A Fusion Table

1. Log in your google account. 

2. Open your Google Drive.

3. In the sidebar on the left, click on "New->More->Connect More Apps"

4. Search for Fusion Tables, click on "Connect"

5. Now, again in the left sidebar, click on "New->More->Google Fusion Tables(A green icon with a white zigzagging line through it)"

6. Choose one of the three options to create a new table.

### Critical Concepts about a Fusion Table:

* Table ID(Unique ID number of a table)

1. In the menu, click on "file->about this table"

2. The last entry is the table ID.

* Access Control

1. Click on "file->share"

2. By default, a table is private at first-only the creator can access this table. To invite more editors,  Type in the names or email addresses to be invited. 

3. To change the access settings, click on "change..." below "Who can access". 

* Table Management

1. Edit Columns and Rows

2. Add a new visualization style

3. Merge two tables or Create a View(A subset of a table)

## For Programmers:

It takes several steps to create a project, and interact with Fusion Tables in Java.

### Acquiring and using a client ID

Every request your application sends to the Fusion Tables API needs to identify your application to Google.

If the request requires authorization (such as a request for an individual's private data), then the application must provide an **_OAuth 2.0 token_** with the request. 

If the request doesn't require authorization (such as a request for public data), then the application must provide **_either the API key or an OAuth 2.0 token_**, or both—whatever option is most convenient for you.

So, [OAuth 2.0 token](https://developers.google.com/identity/protocols/OAuth2) works in both cases. Let's use the token!

To get an OAuth 2.0 token(https://developers.google.com/fusiontables/docs/v2/using#auth):

1. Login your Google Account(Better NOT be your A&M account).

2. Go to the [Google Developers Console](https://console.developers.google.com/).

3. In the top bar, Click on "Select a project". Then, in the dropdown menu, click on "Create a project...". Type in the project name, and create a project.

4. Now, on the left top corner, click on the 'menu' icon(3 white bars to the left of 'Google Developers Console'). In the dropdown menu, click on 'API manager'.

5. In the left sidebar, choose "Overview". Then, choose "Google APIs", search for "Fusion Tables", click on "Enable API".

6. In the left sidebar, choose "Credentials". Then, in the menu on the top, choose the "OAuth consent screen" tag. Type in your email address and the name of the project. Scroll down to the bottom and click on "Save".

7. Now, in the top menu, choose "Credentials". Click on "New Credentials". In the dropdown menu, choose "OAuth Client ID". 

8. What to do next depends on the application type:

* For a Java App: Choose the type "Other", and type in a name for the project. Click on "Create".

* For an Android App: There is an additional step: Getting your [package name](https://developer.android.com/guide/topics/manifest/manifest-element.html#package) and SHA-1 fingerprint.

To get your package name: https://help.tune.com/marketing-console/finding-your-apps-package-name/

To get your SHA-1 fingerprint: http://www.truiton.com/2015/04/obtaining-sha1-fingerprint-android-keystore/

Finally, download the Client ID JSON object(Click on the downward arrow on the right).

### Creating a Java project for Fusion Tables

* Download the  Fusion Tables API(version 2) Client Library for Java from https://developers.google.com/api-client-library/java/apis/fusiontables/v2. In this zip file, The **libs** folder contains all the of the globally applicable dependencies you might need across all application types.

* Create a new project in IntelliJ. There are 3 things to add to your project, as we did in JDBC(https://stackoverflow.com/questions/1051640/correct-way-to-add-external-jars-lib-jar-to-an-intellij-idea-project):

1. Add the **libs** folder to your project. 

2. Add the jar file `google-api-services-fusiontables-v2-rev5-1.21.0.jar` (which can be found in the zip file) to your project.

3. Add `servlet-api` JAR to your project. Downloading Link: https://drive.google.com/file/d/0B8nAMK2N4ng_bS1ROXNfekpxaFk/view. This is to launch a web page which allows the client to authenticate and allow changes to be made to the client Fusion Table.

* Add the Client ID JSON object(which is downloaded in the previous step) to the .src folder of your project.

* You should be good to go now. Try the [sample code](https://github.com/CourseReps/ECEN489-Spring2016/tree/master/Students/efc322/Sample_Code_For_Fusion_Tables)(which is in my folder, `efc322`, in the course repository), or learn the Fusion Tables API and write your own code!

NOTE: If you decide to run the sample code first, you need to modify the name of your client ID JSON object file, and make sure a Fusion Table with a proper name has been created in your Google Drive.

### Using the Fusion Tables APIs
First, it's necessary to know the basic concepts in Fusion Tables: https://developers.google.com/fusiontables/docs/v2/getting_started#background-concepts

#### Basic Steps:

Try to read the sample code I've uploaded first.

For the info. about how OAuth 2.0 works: https://developers.google.com/identity/protocols/OAuth2#basicsteps

For more details on the functions and classes associated with Fusion Tables: https://developers.google.com/resources/api-libraries/documentation/fusiontables/v2/java/latest/

#### Basic Syntax of a data request:

The Google Fusion Tables API v2.0 uses the verbs from HTTP protocol to send data requests to Google Server(Regardless of which you use, the URI starts with: `"https://www.googleapis.com/fusiontables/v2"`):


* Using [REST](https://en.wikipedia.org/wiki/Representational_state_transfer) for tables, columns, styles, and templates

Format: `https://www.googleapis.com/fusiontables/v2/resourceID?parameters`

Check some Examples here: https://developers.google.com/fusiontables/docs/v2/getting_started#REST

![](https://github.com/CourseReps/ECEN489-Spring2016/blob/master/Students/efc322/ImagesForTutorial/BasicOperations1.png)

* Using SQL for rows 

Format: `www.googleapis.com/fusiontables/v2/query?sql=query`, where query is a valid SQL query. 

Check some examples here: https://developers.google.com/fusiontables/docs/v2/getting_started#SQL

![](https://github.com/CourseReps/ECEN489-Spring2016/blob/master/Students/efc322/ImagesForTutorial/BasicOperations2.png)

**Details on Syntax in Fusion Tables:** 

Basic Operations: https://developers.google.com/fusiontables/docs/v2/getting_started#background-operations

More Details on the Basic Operations: https://developers.google.com/fusiontables/docs/v2/using#WorkingTables

References: https://developers.google.com/fusiontables/docs/v2/reference/

# Useful Links

[Help Page for Fusion Tables](https://support.google.com/fusiontables/?hl=en#topic=1652595)

[Fusion Tables Public Data](https://research.google.com/tables?corpus=fusion&hl=en)

[Google Developers Console](https://console.developers.google.com/)

[OAuth 2.0 token](https://developers.google.com/identity/protocols/OAuth2)

[Getting a client ID for an Android App](https://support.google.com/cloud/answer/6158849?hl=en#android)

[Fusion Tables API Guidance](https://developers.google.com/fusiontables/?csw=1)

[Fusion Tables API in Java](https://developers.google.com/api-client-library/java/apis/fusiontables/v2)

[References-Fusion Tables Java API](https://developers.google.com/resources/api-libraries/documentation/fusiontables/v2/java/latest/)
