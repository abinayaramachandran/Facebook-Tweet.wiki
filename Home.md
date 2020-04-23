Project 1 :  Social Web Portal on GAE using GAE Datastore.

Introduction and Purpose :

Application Name - Facebook-Tweet

URL - https://apps.facebook.com/501150787223875

JavaDoc URL - http://csweb01.csueastbay.edu/~zj2583/doc/

Link To Youtube URL - https://youtu.be/NdIVgLRExE0

Javacode Doc is attached as doc folder in githubrepository 

Facebook-Tweet is a Social Network Application on Facebook similar to twitter.
It uses Facebook APIs to implement this application. 
The Application is deployed on Google App Engine .
It collects and stores data during runtime using Google App Engine Datastore.

The main purpose of this application is to learn about Facebook apis and Google App 
Engine and few of its features. This application helped our group members to explore about the
queries used in Datastore and various plugins available on facebook like sharing and sending messages to friends through our application.

DESCRIPTION OF CODE & GITHUB REPOSITORY

GitHub repository screenshot

![https://user-images.githubusercontent.com/61173798/80116272-9e615e00-853a-11ea-8102-26bed58b6188.png](https://user-images.githubusercontent.com/61173798/80116272-9e615e00-853a-11ea-8102-26bed58b6188.png)

GitHub commit screenshot

![https://user-images.githubusercontent.com/61173798/80116405-c81a8500-853a-11ea-9d85-4ddf519db022.PNG](https://user-images.githubusercontent.com/61173798/80116405-c81a8500-853a-11ea-9d85-4ddf519db022.PNG)

Interface
tweet.jsp :Is a JSP page showing the main page of the application, which allows users to enter the tweet, post the tweet and send the tweet as a message. This page also retrieves tweets of a particular user and displays it and allows the user to delete if needed. It also displays tweets which are popular of all the users.

friendstweet.jsp : This JSP page displays all the tweets posted by the user’s friends except for the tweets of user.

getmytweet.jsp : This JSP page displays any tweet when clicked on it and the count of how many times it has been viewed and the date and time that tweet was created.

toptweet.jsp : This JSP page displays the tweets created by the user’s friends in the order of most viewed tweets first and the least viewed at the last. Here tweets are sorted in descending order according to their view count.

direct_tweet.jsp:



GaeStoreServlet : This java servlet allows to make a connection with the datastore, to create an entity and set properties to that entity via the information collected from the user from the http request made by the user. This property is set to the entity through the doGet method of the servlet.

FBTweetServlet : This java servlet is to set the content type in which the response needs to be received from the http request made by the user.


Demonstration Of Application Working

1.Tweet Page

https://user-images.githubusercontent.com/61173798/80116648-10d23e00-853b-11ea-860b-3b9cf21b3eec.PNG

2.Create Tweet
https://user-images.githubusercontent.com/61173798/80116769-3a8b6500-853b-11ea-8b1e-ab5f8a5b96c6.PNG

3.Share on timeline

4.Send Direct Message

https://user-images.githubusercontent.com/61173798/80116957-6dcdf400-853b-11ea-81c1-9876a3f336b1.PNG

5. View My Tweets

https://user-images.githubusercontent.com/61173798/80117057-8e964980-853b-11ea-95a2-0756f6a80a42.PNG

6. Top 10 tweets with more number of count

https://user-images.githubusercontent.com/61173798/80117139-a40b7380-853b-11ea-960d-75e75241bf74.PNG

7. Friend's Tweet Page
https://user-images.githubusercontent.com/61173798/80117228-c604f600-853b-11ea-8e6c-c90e44ba665e.PNG

GAE ISSUES AND GAE DATASTORE:

Part 1: Issues and changes made
	We did not face any issues using the Google App Engine. We created a project on GAE and deployed our project from eclipse to the project in GAE and could find that the project is working completely after being deployed to GAE.




Part 2: 
The data being stored in the GAE Datastore are Name/ID, firstname ,lastname, picture, status,timestamp, visited count, user_id


COLUMN_NAME                          Description
Name/ID                              unique id(key) being generated for each entry into the table
Firstname & Lastname                 Name of user posting tweet
Picture                              Profile picture of user posting
Status                               Tweet Posted
Timestamp                            Date & Time of tweet posted
Visited count                        Number of times the tweet was viewed
user_id                              Id of user logged into app

8.Entity of DataStore Screenshot
https://user-images.githubusercontent.com/61173798/80117516-23994280-853c-11ea-89d7-8319c3e061cd.PNG

Data to this datastore is added and deleted by Java Servlets. 
GaeStoreServlet takes care of the data being stored in the datastore and the DeleteTweet.java helps in deleting an entry from the datastore.

9.GAE Dashboard

https://user-images.githubusercontent.com/61173798/80117939-a1f5e480-853c-11ea-82c8-f176cae0f054.PNG








