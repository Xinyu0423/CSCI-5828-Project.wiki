## Web application basic form, reporting: 
In this project, we are going to build a website for merchants to display products. On this website, users would be able to search, view products, The website would support order management, product management and administration.
we are going to use React.js to build the frontend and Flask as the backend server. We are going to use gradle as build tool and github actions as CI/CD platform. We plan to use docker container to test and deploy our work.
## Data collection Batch worker:
We collected the data from Amazon, github and unsplashed. The product information we get from Amazon are injected into our database. We used Github trending api to retrieve the top trending repos from Github, and we used unsplashed random image api to generate random images in product info page. 

## Data Analyzer Implementation:
For data analyzer, we first tried to use amazon api which can return the trending/top selling products currently on Amazon, but using this api call is not free and the price is overwhelming for us. So we turned to Goole trending search which is a api call returns the trending searches in last 24 hours, but there were just too many information, one single search result could be 10-20 characters, which is not appropriate to present it in our website. Therefore we gave up to use these two APIs, in the end, we chose to use github trending api which returns the most trending github repo on github currently. To use the API, we also created a async function to retrieve the Promise object the API returns, then use await function to get the JSON object from the returned Promise object.\
[![trends.png](https://i.postimg.cc/d3HsP03V/trends.png)](https://postimg.cc/Cn8TbSb3)

After acquire the data, we then rank the repos by stars they have, to see which is the most trending repo on Github currently.\
[![rank2.png](https://i.postimg.cc/c1j2jY48/rank2.png)](https://postimg.cc/9zdLwD9W)

You can also find out that we also rank our products in the main page by their ratings:\
[![rank1.png](https://i.postimg.cc/fbL1pvXm/rank1.png)](https://postimg.cc/dhbWTr5V)

## Unit tests:
### Testing on "product" Api 
Here is the "product" api we are testing on.
[![5828api.png](https://i.postimg.cc/yxcf6Qm5/5828api.png)](https://postimg.cc/0K5GcCHd)
[![productapi.png](https://i.postimg.cc/t42BgV6X/productapi.png)](https://postimg.cc/QFKQ4CSP)
We test it with product name, rating, pid and prices on different items with the code below.
```
var jsonData = JSON.parse(responseBody);
//Test the first product name
tests["name"] = jsonData[0].name === "Echo Dot (3rd Gen) ";
//Test second product rating
tests["rating"] = jsonData[1].rating === 4.5;
//Test third product pid
tests["pid"] = jsonData[2].pid === 100003;
//Test fourth product price
//This one should fail because price is 50 but we input 60
tests["price"] = jsonData[3].price === 60.0;
```
For the forth test case, we put 60 instead of 50 to check if it fail (it should fail because the price for the item is 50.0).\
Below is the testing result
<a href="https://ibb.co/6nkg8kf"><img src="https://i.ibb.co/7Yq2Qq6/2021-04-27-5-56-51.png" alt="2021-04-27-5-56-51" border="0"></a>

### Testing on "order" api
Here is the order api we are testing on
[![orderapi.png](https://i.postimg.cc/dtD29SZK/orderapi.png)](https://postimg.cc/KRS3Gf59)
[![orders.png](https://i.postimg.cc/nhj1nwn1/orders.png)](https://postimg.cc/Bj3FgpL8)
We test the oder "oid", "quantity" and "o_pid"\
```
var jsonData = JSON.parse(responseBody);
//Test the first item oid
tests["oid"] = jsonData[0].oid === 101;
//Test the second item o_pid
tests["o_pid"] = jsonData[1].o_pid === 100004;
//Test the first item quantity
tests["quantity"] = jsonData[0].quantity === 1;
```
For quantity, we put 1 instead of null to check if it returns correct value (the test for quantity should fail because it is null but we put 1).\
Here is testing result
<a href="https://ibb.co/84wc7Ln"><img src="https://i.ibb.co/mFK8cVr/2021-04-27-6-10-33.png" alt="2021-04-27-6-10-33" border="0"></a>

## Data persistence any data store
We store our data in Heroku Postgresql database, which can be accesssed and managed through pgadmin after input credentials 
[![database-pg-5828.png](https://i.postimg.cc/jq4PFf2T/database-pg-5828.png)](https://postimg.cc/6TT87yCb)
or you can view the data through dataclip on Heroku:
[![dataclip-5828.png](https://i.postimg.cc/MGnYkp4D/dataclip-5828.png)](https://postimg.cc/bGjnkpqD)

## Rest collaboration internal or API endpoint
As mentioned above, we had used [unsplashed random image api call](https://source.unsplash.com/), which returns a random image from unsplashed website. And we use the image as our product image.
[![unsplashed.png](https://i.postimg.cc/DyWfXVtN/unsplashed.png)](https://postimg.cc/tYjGKcRd)
We also used [Github trending api](https://www.npmjs.com/package/github-trends-api) to get the most trending repos from Github, the api returns a promise object which we set up an async function to get the value from the object.\
[![trends2.png](https://i.postimg.cc/fWVkx0d5/trends2.png)](https://postimg.cc/F1Q9vzDJ)
## Product environment
For project development, we installed npm package so we don't have to worry about dependencies and packages. \
[![npm1.png](https://i.postimg.cc/wTdH7tQ1/npm1.png)](https://postimg.cc/pyk3SL7v)

To set up the environment, just run 
_npm install_ 
_npm run dev_
You can start to test and develop the program.
For the development in team, we created a special github repo just for project development, each of us pushed our works to individual branch after development. And in the end of the project, we created pull and merge requests to merge each branch to get the complete working application. There is also a Heroku app called dev for us to test our deployment(in case the packages we install locally can't be installed on Heroku). After final update, the Heroku dev app was deleted.\
This is what our dev repo looks like\
[![dev-branch.png](https://i.postimg.cc/MKG505DN/dev-branch.png)](https://postimg.cc/fk6YDx1f)
## Integration tests
For integration tests, after each changes had been made on dev repo, the team will test the changes on our dev Heroku app. Also throughout the testing, the team also watched reponse time, through put and Heorku build logs to see if there is any problems. For each change, we will raise an issue on Github, the issue would be closed after we test it out.
After testing on individual branches, we also merged and pull the changes from different branches to the dev branch, and we tested the dev branch on Heroku/local by monitoing the reponse time, through put, local build logs, etc. \
[![github-branches.png](https://i.postimg.cc/0NLmSdQg/github-branches.png)](https://postimg.cc/GBxHwDGz)

## Using mock objects or any test doubles
we wrote pytest file for testing our own api calls.\
[![testpy.png](https://i.postimg.cc/Gh6xGyp1/testpy.png)](https://postimg.cc/MvbB8XRs)
The code above is to test the api we wrote on our own, to retrieve data from database. Here you can find our 
[api page](http://csci5828api.herokuapp.com/api/)
We also created multiple console.log function to test api output while we running the project locally:\
[![console.png](https://i.postimg.cc/LsvS0fhJ/console.png)](https://postimg.cc/rdd7DD1T)

## Continuous integration
We used Github workflows to setup continous integration:\
[![workflows1.png](https://i.postimg.cc/Cxs6m586/workflows1.png)](https://postimg.cc/4Yn53JBz)
[![workflows2.png](https://i.postimg.cc/1t2Wfqx4/workflows2.png)](https://postimg.cc/njKKWMht)

We used workflows to handle common build tasks, like continuous delivery and continuous integration, by creating a series of YAML files that contain a series of actions that determine our workflow. This is what our yaml file looks like:\
[![yaml.png](https://i.postimg.cc/1X0psnsk/yaml.png)](https://postimg.cc/XBJZgvZL)

## Production monitoring instrumenting
Since we deployed our app on Heroku, we used Heroku built-in tools(metrics) to monitor our application. Herok has different tools to monitor the app as soon as it has been deployed on Heroku:\
[![memo-usage.png](https://i.postimg.cc/KvwZx9sy/memo-usage.png)](https://postimg.cc/svPFJJrn)
[![response-time.png](https://i.postimg.cc/vHMK95g6/response-time.png)](https://postimg.cc/NLJbv9xg)

## Acceptance tests
We ran the external acceptance testing after our app had been deployed, we let our friends who didn't know the application to use and test the website. Also each of the team member performed internal testing for the parts who hadn't participated.

## Event collaboration messaging
For messaging, the team used RabbitMQ for messaging. Although it is still under development, part of the functions have been finished, where we sent the product information to the queue for future works.\
[![messageing.png](https://i.postimg.cc/q7GMnqKG/messageing.png)](https://postimg.cc/rdKk28Qd)

## Continuous delivery
For continous delivery, after Heroku has been connected to our Github repo, any chances made on Github will be displayed on Heroku app. But before the code has been pushed to the main branch, we will first test the new code in other branches, and in dev branch, we will create a pull request, to pull the changes the developers made to the dev branch, and test the applicaiton there. Until everything have been tested, we will merge the dev branch to the current main branch, then Heroku will rebuild again for the new changes. The graph below can describe what we have done for continous delivery.\
[![ci.jpg](https://i.postimg.cc/jjYYjcnw/ci.jpg)](https://postimg.cc/9Dbn8GpC)

