## Project introduction
In this project, we are going to build a website for merchants to sell products. On this website, users would be able to search, view and purchase products, the merchant would be able to post products, accept orders, and monitor sales. The website would support user management, merchant management, product management and administration.   

In this project, we are going to use React.js to build the frontend and Flask as the backend server. We are going to use gradle as build tool and github actions as CI/CD platform. We plan to use docker container to test and deploy our work. 

Our team would use Github projects to organize our development and we are going to follow an agile workflow. We are to hold weekly sprints and conduct daily scrums to make sure the project is on the right track. 

## Deployment
Since we are developing our app in another repo, you probably noticed that there are not much activities going on this repo except documentation part, the other repo can be found [here](https://github.com/kevgao/csci5828)\
You can find our web application here: [QXAAD](https://csci5828app.herokuapp.com/)

## Project tools
We are going to use [Github Projects](https://github.com/Xinyu0423/CSCI-5828-Project/projects/5) to track user stories. Backend is written in Python and Flask. We are using Next.js which is web framework based on React to write frontend. We are going to use Postman to write and test our apis.\

## Project deployment
We are going to use Heroku to deploy our web application



## Design decisions we have made
One decision we made is to separate frontend and backend through restful API design. For better cooperation of our team members, splitting our project into several durable fractions would be the best practice. In the aspect of build the website, frontend and backend are the two major parts. Naturally we would build an abstraction or interaction layer between frontend and backend to separate them for concurrent design and coding. Consequently we choose to use the restful API design as our interaction between frontend and backend. Moreover, with the handful features of Postman on APIs, we are able to build a test suite for the backend and also a mock API server for the frontend, which is very helpful.

## Coordination with team
We are using Slack to communicate, anything about the project will be posted in the Slack channel. The team is meeting weekly on Zoom. 

## Final Project Status
Most of the backend works have been finished in week 15, and major part of the frontend features have been finished. The only part that are not finished is user login/register feature. 

## Design Details
Since we are building up a web application, therefore the design can be split into two parts, frontend and backend.
### Backend
For backend which is in app folder, contains the api calls and database tables schemes.
We used Postman to develop APIs for our website, also Postman provides API testing and documentation. \
[![postman-api.png](https://i.postimg.cc/SKMpTrcR/postman-api.png)](https://postimg.cc/GBdN9v7n)

For database design, we used sqlalchemy to build up our database schemes.\
[![database-sqlalchemy.png](https://i.postimg.cc/Gtq08Sn7/database-sqlalchemy.png)](https://postimg.cc/bSDV4gJk)

After APIs and database schemes have been created, we deployed our API on heroku to test our API and  check database status in real time, the link can be found here: [API](http://csci5828api.herokuapp.com/api/)

### Frontend
We used Next.js to create and design our frontend, Next.js is react framework which is really useful to build web application. \
All of our web pages contains header which we created in component folder, headers contains redirect links for users to go to different web pages when they are viewing our website. And search bar is also built in the header.\
For retrieving and presenting data in our web pages, we used the async function in next.js to retrieve data from our database. \

[![retrieve-data.png](https://i.postimg.cc/wjFVK8cb/retrieve-data.png)](https://postimg.cc/xXJHHZZK)
For retrieving multiple objects, we first retrieve the objects and create path, then present required item in the corresponding web page, this process used the two functions: getStaticPaths() and GetStaticProps().\

[![retrieve-multiple-data.png](https://i.postimg.cc/MGFmT7L7/retrieve-multiple-data.png)](https://postimg.cc/XZ9C1C4q)

For data analyzer, we first tried to use amazon api which can return the trending/top selling products currently on Amazon, but using this api call is not free and the price is overwhelming for us. So we turned to Goole trending search which is a api call returns the trending searches in last 24 hours, but there were just too many information, one single search result could be 10-20 characters, which is not appropriate to present it in our website. Therefore we gave up to use these two APIs, in the end, we chose to use github trending api which returns the most trending github repo on github currently. To use the API, we also created a async function to retrieve the Promise object the API returns, then use await function to get the JSON object from the returned Promise object. \
[![trends.png](https://i.postimg.cc/d3HsP03V/trends.png)](https://postimg.cc/Cn8TbSb3)


## Work distribution


|Name|Works|Week 10 Iteration|Week 11-13 Iteration|Week 14-15 Iteration
|:---|:---|:---:|:---:|:---:|
|Qiuyang Wang|_documentation/ frontend development/ backend development_|product image function development|main page development/product info page/about project page/product info page development|main,product,product_info,trending api, order page development and testing, database management|
|Xinyu Jiang |_documentation/essay reviews/Weekly essays/frontend development_|essay 4/frontend development|Essay Review/Frontend Development|Weekly essay/Frontend development/Essay Review|
|Ange-Thierry Ishimwe |_documentation/ frontend development_|essay 4, essay 4 reviews|main page development/ search bar|search bar development|
|Ann Marie Mahon |_documentation/ frontend development_|essay 4 markdown convert|
|Duanfeng Gao|_backend development/ application deployment/ frontend development_|backend development, project build|Continous integration, unit tests, production, moniroting web app|Continous integration, unit tests, production, moniroting web app|
