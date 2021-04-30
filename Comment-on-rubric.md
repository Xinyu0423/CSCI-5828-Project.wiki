## Web application basic form, reporting: 
In this project, we are going to build a website for merchants to sell products. On this website, users would be able to search, view and purchase products, the merchant would be able to post products, accept orders, and monitor sales. The website would support user management, merchant management, product management and administration.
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

## Integration tests

## Using mock objects or any test doubles

## Continuous integration

## Production monitoring instrumenting

## Acceptance tests

## Event collaboration messaging

## Continuous delivery


