## Goal/Objectives

Provide a suitable system architecture which would freely provide ranking of companies ordered by different financial equations

### Features as a System

Generate a ranking of most valuable companies through several financial summaries such as income statement, balance sheet, cashflow, those types of financial summary will be called: IBC
The system through IBC values will perform different financial equations, it will return a kind of punctuation and will be assigned to the company in order to generate the Ranking.

Those Rankings will be spited by each one of followed topics:
region
 country
 specific unit type of IBC
 company sector
 company industry. 

### As a User

In the webApp the user will be able to choose different pricing plan which each of one will have different budgets and provide different benefits to the final user.

The benefits of these pricing plans are related to see different statistics on the web app
where the user will be able to see those Rankings through a payment successful.


## Assumptions
* This is a high level design, is not meant to hold specifics of implementation of the presented components on this system.

* All the companies financial summary data or better called IBC from the last 3 years and will be obtained from the website www.investing.com through of using scraping methods.

* With the IBC, equations are made that will result in company points and with those company points the companies will be ranked
* Rankings will be generated for each of the following criteria: world, region, country, specific unit type of IBC, company sector, and company industry.

* We will provide a WebApp where will see those rankings and the IBC statics of the companies.

* The WebApp will provide a pricing plan where the final user, will, can purchase a different style of plan. the plan will provide the possibility of see different quantities and type of rankings (the most valuable will be the global, and followed by region, the minors valuables will be the ranking by country).

