## Data Analyzer Implementation:
For data analyzer, we first tried to use amazon api which can return the trending/top selling products currently on Amazon, but using this api call is not free and the price is overwhelming for us. So we turned to Goole trending search which is a api call returns the trending searches in last 24 hours, but there were just too many information, one single search result could be 10-20 characters, which is not appropriate to present it in our website. Therefore we gave up to use these two APIs, in the end, we chose to use github trending api which returns the most trending github repo on github currently. To use the API, we also created a async function to retrieve the Promise object the API returns, then use await function to get the JSON object from the returned Promise object.\
[![trends.png](https://i.postimg.cc/d3HsP03V/trends.png)](https://postimg.cc/Cn8TbSb3)

After acquire the data, we then rank the repos by stars they have, to see which is the most trending repo on Github currently.\
[![rank2.png](https://i.postimg.cc/c1j2jY48/rank2.png)](https://postimg.cc/9zdLwD9W)

You can also find out that we also rank our products in the main page by their ratings:\
[![rank1.png](https://i.postimg.cc/fbL1pvXm/rank1.png)](https://postimg.cc/dhbWTr5V)

## Test Cases Implementation:
### Testing on "product" Api 
Here is the "product" api we are testing on.
```
[
    {
        "pid": 100001,
        "name": "Echo Dot (3rd Gen) ",
        "intro": "Meet Echo Dot - Our most popular smart speaker with a fabric design. It is our most compact smart speaker that fits perfectly into small spaces.",
        "price": 40.0,
        "rating": 4.7
    },
    {
        "pid": 100002,
        "name": "Amazon Smart Plug",
        "intro": "Amazon Smart Plug works with Alexa to add voice control to any outlet.",
        "price": 25.0,
        "rating": 4.5
    },
    {
        "pid": 100003,
        "name": "Wyze Cam v3 1080p HD Indoor/Outdoor Video Camera",
        "intro": "Color Night Vision: Record night time video in full, vivid color in environments up to 25x darker than traditional cameras.",
        "price": 30.0,
        "rating": 4.8
    },
    {
        "pid": 100004,
        "name": "Fire TV Stick 4K streaming device with Alexa Voice Remote",
        "intro": "Watch favorites from Netflix, YouTube, Prime Video, Disney+, Apple TV+, HBO Max, and more. Stream for free with Pluto TV, IMDb TV, and more.",
        "price": 50.0,
        "rating": 4.3
    }
]
```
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
```
[
    {
        "oid": 101,
        "address": null,
        "item": null,
        "quantity": null,
        "o_pid": 100001
    },
    {
        "oid": 102,
        "address": null,
        "item": null,
        "quantity": null,
        "o_pid": 100004
    }
]
```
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
