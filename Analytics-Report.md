# Analytics Report

## section 1= Google Analytics.
A summary of implemented both client and server side analytic options:
There are two different kind of setup we have done to set up client and server side analytics. Client side we have to set up an admin account and integrate our app. Whereas for the server side the standard code we have to add in our code.

### Google Analytics: Client-side implementation:
The following steps shows the step by step client side analytics setup:

Step 1: Sign into the analytics account using the url: analytics.google.com

Step 2 : Being an admin, create an account.
![](https://github.com/abinayaramachandran/Facebook-Tweet/blob/master/tmp/1.png)

Step 3: Account details setup by filling “account name”
![](https://github.com/abinayaramachandran/Facebook-Tweet/blob/master/tmp/2.png)

Step 4: Choose the analytics for web application.
![](https://github.com/abinayaramachandran/Facebook-Tweet/blob/master/tmp/3.png)

Step 5: Fill in the website name and for the website url- inserted our facebook application URL.
![](https://github.com/abinayaramachandran/Facebook-Tweet/blob/master/tmp/4.png)

Step 6: After the setup, website tracking information can be seen in tracking code under admin, like tracking id and the piece of code should be added in all our .jsp pages. The tracking id is the one which links  application to analytics account.
![](https://github.com/abinayaramachandran/Facebook-Tweet/blob/master/tmp/5.png)
Step 7: After connection, we will be able to see our application under an analytics a
ccount.

![](https://github.com/abinayaramachandran/Facebook-Tweet/blob/master/tmp/6.png)

Google Analytics: Server-side implementation:
Create src/main/java/com/google/appengine/analytics/tracking/ in the project and now create java class file with name GoogleAnalyticsTracking copy and paste the code present in the link below.
https://github.com/GoogleCloudPlatform/appengine-googleanalytics-java/blob/master/src/main/java/com/google/appengine/analytics/tracking/GoogleAnalyticsTracking.java

### Metric 1: Realtime->content
## 1.1.a: metric 1- provide a graphs/plots/visualizations:
![](https://github.com/abinayaramachandran/Facebook-Tweet/blob/master/tmp/7.png)

## 1.1.b: Interpret the metric 1's trends:
This metric provides below information
Number of active users at the point of time - In our case, there were 6 active users using our application.
Number of page views per minute in the form of bar chart - when multiple users using it shows at that minute how many pages have been viewed.
Number of page views per second in the form of bar chart.
Name of the active pages with page title and count of pageviews for each page at the point of time- In our case, we can know friends tweet page (means 2 users are viewing friends tweets ) and 1 user is seeing top tweets. 
Name of the active pages with their page title with number of pageviews for each page in the last 30 mins from that point of time.
The above information provides a number of active users using our application along with the active pages with a number of hits. It also provides information on active pages on our facebook app for last 30 mins with their page titles and number of hits per each page.
All this information is useful for a developer to understand what are the pages that are being viewed most and at what time.
## 1.1.c: limitations of metric
When there are many active users and hitting multiple pages tracking information is hard as it keeps on updating. Real time is limited to only page view options.


### Metric 2: Audience->behaviour-> new vs returning
## 1.2.a: metric 2- provide a graphs/plots/visualizations:
Depicts Overall view of “Audience”
![](https://github.com/abinayaramachandran/Facebook-Tweet/blob/master/tmp/8.png)

Depicts the New vs Returning user behaviour graph for day and table
![](https://github.com/abinayaramachandran/Facebook-Tweet/blob/master/tmp/9.png)

## 1.2.b: interpret the metric 2's trends:
This metric provides comparison between new user and returning user. Metrics depict the following information.
* It provides a number of users in day- In our case, the more number of users using the application in the later part of day(around night time). 
* 33.3% of returned users have been using application and the other 70% are new users.
* Comparison between new users and returning users for the below metrics.
   1. Sessions: Total number of Sessions within the date range. A session is the period time a user is actively engaged with your website, app, etc. All usage data (Screen Views, Events, Ecommerce, etc.) is associated with a session.
   2. Bounce Rate: The percentage of single-page sessions in which there was no interaction with the page. A bounced session has a duration of 0 seconds.
   3. Page/Session: Pages/Session (Average Page Depth) is the average number of pages viewed during a session. Repeated views of a single page are counted.
   4. Average Session Duration:  The average length of the session.
   5. Goal Conversion Rate: The sum of all individual goal conversion rates.
   6. Goal Completions: The sum of all individual goal conversion rates.
   7. Goal Value: Total Goal Value is the total value produced by goal conversions on your site. This value is calculated by multiplying the number of goal conversions by the value that you assigned to each goal.

The above information is used in our facebook app to understand the new user and returning user by using the metrics provided. This metric is generally helpful to understand new visitors and returning visitors for their site by using the above values. It gives the speculation of how users use the application timely, and in which time more number traffics can be occured.


## 1.2.c: limitations of metric 2
At a particular point of time we cannot specifically find the number of new users as the returning users count is already added to the new user count.

### Metric 3 : Audience-> behaviour -> engagement
## 1.3.a: metric 3- provide a graphs/plots/visualizations:
![](https://github.com/abinayaramachandran/Facebook-Tweet/blob/master/tmp/10.png)


   


