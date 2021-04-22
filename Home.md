## Project introduction
In this project, we are going to build a website for merchants to sell products. On this website, users would be able to search, view and purchase products, the merchant would be able to post products, accept orders, and monitor sales. The website would support user management, merchant management, product management and administration.   

In this project, we are going to use React.js to build the frontend and Flask as the backend server. We are going to use gradle as build tool and github actions as CI/CD platform. We plan to use docker container to test and deploy our work. 

Our team would use Github projects to organize our development and we are going to follow an agile workflow. We are to hold weekly sprints and conduct daily scrums to make sure the project is on the right track. 

## Project tools
We are going to use [Github Projects](https://github.com/Xinyu0423/CSCI-5828-Project/projects/5) to track user stories. Backend is written in Python and Flask. We are using Next.js which is web framework based on React to write frontend. 

## Project deployment
We are going to use Heroku to deploy our web application



## Design decisions we have made
One decision we made is to separate frontend and backend through restful API design. For better cooperation of our team members, splitting our project into several durable fractions would be the best practice. In the aspect of build the website, frontend and backend are the two major parts. Naturally we would build an abstraction or interaction layer between frontend and backend to separate them for concurrent design and coding. Consequently we choose to use the restful API design as our interaction between frontend and backend. Moreover, with the handful features of Postman on APIs, we are able to build a test suite for the backend and also a mock API server for the frontend, which is very helpful.

## Coordination with team
We are using Slack to communicate, anything about the project will be posted in the Slack channel. The team is meeting weekly on Zoom. 

## Work distribution


|Name|Works|Week 10 Iteration|Week 11-13 Iteration|Week 14-15 Iteration
|:---|:---|:---:|:---:|:---:|
|Qiuyang Wang|_documentation/ frontend development/ backend development_|product image function development|main page development/product info page/about project page/product info page development|main,product,product_info,trending api, order page development and testing, database management|
|Xinyu Jiang |_documentation/essay reviews/Weekly essays/frontend development_|essay 4/frontend development|Essay Review/Frontend Development|Weekly essay/Frontend development/Essay Review|
|Ange-Thierry Ishimwe |_documentation/ frontend development_|essay 4, essay 4 reviews|main page development/ search bar|search bar development|
|Ann Marie Mahon |_documentation/ frontend development_|essay 4 markdown convert|
|Duanfeng Gao|_backend development/ application deployment/ frontend development_|backend development, project build|Continous integration, unit tests, production, moniroting web app|Continous integration, unit tests, production, moniroting web app|
