GAE ISSUES AND GAE DATASTORE:

**Part 1: Issues and changes made**

We did not face any issues using the Google App Engine. We created a project on GAE and deployed our project from eclipse to the project in GAE and could find that the project is working completely after being deployed to GAE.

**Part 2: **
The data being stored in the GAE Datastore are Name/ID, firstname ,lastname, picture, status,timestamp, visited count, user_id


/***
| __Column Name__         | __Description__ |
|-------------------------|------------------|
| Name/ID                 | unique id(key) being generated for each entry into the table| 
|-------------------------|-----------------------------------|
| Firstname & Lastname   | Name of user posting tweet| 
|-------------------------|------------------|
|Picture                  | Profile picture of user posting| 
|-------------------------|------------------|
|Status                 | Tweet Posted| 
|-------------------------|------------------|
|Timestamp    | Date & Time of tweet posted| 
|-------------------------|----------------------------|
|-----------------------------|--------------------|
|Visited count   | Number of times the tweet was viewed|
|-------------------------|------------------| 
|user_id  | Id of user logged into app| 
***/

**App usage screenshot**

<img width="960" alt="appusage" src="https://user-images.githubusercontent.com/61173798/80155579-d5edfb80-8576-11ea-8519-29e8da7167d6.PNG">


**Entity of DataStore Screenshot**

Data to this datastore is added and deleted by Java Servlets. 
GaeStoreServlet takes care of the data being stored and deleted in the datastore .


<img width="960" alt="datastore" src="https://user-images.githubusercontent.com/61173798/80155660-05046d00-8577-11ea-91c7-d6188ea35967.PNG">


GAE Dashboard

<img width="960" alt="dashboard" src="https://user-images.githubusercontent.com/61173798/80155847-6af0f480-8577-11ea-998f-51f32b0b249c.PNG">





