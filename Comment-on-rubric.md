## Data Analyzer Implementation:
For data analyzer, we first tried to use amazon api which can return the trending/top selling products currently on Amazon, but using this api call is not free and the price is overwhelming for us. So we turned to Goole trending search which is a api call returns the trending searches in last 24 hours, but there were just too many information, one single search result could be 10-20 characters, which is not appropriate to present it in our website. Therefore we gave up to use these two APIs, in the end, we chose to use github trending api which returns the most trending github repo on github currently. To use the API, we also created a async function to retrieve the Promise object the API returns, then use await function to get the JSON object from the returned Promise object.\
[![trends.png](https://i.postimg.cc/d3HsP03V/trends.png)](https://postimg.cc/Cn8TbSb3)

After acquire the data, we then rank the repos by stars they have, to see which is the most trending repo on Github currently.\
[![rank2.png](https://i.postimg.cc/c1j2jY48/rank2.png)](https://postimg.cc/9zdLwD9W)

You can also find out that we also rank our products in the main page by their ratings:\
[![rank1.png](https://i.postimg.cc/fbL1pvXm/rank1.png)](https://postimg.cc/dhbWTr5V)


