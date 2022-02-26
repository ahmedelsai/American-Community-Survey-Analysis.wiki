# Welcome to the American-Community-Survey-Analysis wiki!
![image](https://user-images.githubusercontent.com/84546354/155849539-e1782918-3103-4f95-9981-ff1d67cdb33a.png)

In this project, I will build dashboards that will Analyze American Community Survey To determine the perfect place To set up Cosmetology operator center! 

***
# project steps :
1.question under analysis
2. data acquistion
3. data cleaning

***
# 1.question under analysis:
what sort of demographic factors within the counties of the state of texas are highly associated with **cosmetologist profession**? 

***

# 2. data acquistion
## * selecting data sources
This project uses freely available data from various US governmental agencies.
**the first data source** is **State of Texas data** https://www.tdlr.texas.gov/LicenseSearch/licfile.asp , the state of texas provides you with lists of all the people that are licensed as professionals in the state whether they're barbers , massage practitioners estheticians , all kinds of different professions
our project's scope is **cosmetologists**, if you're not familiar an esthetician is somebody who gives people facials they take care of your skin.
![image](https://user-images.githubusercontent.com/84546354/155850259-874a4721-e43f-45c9-b4e4-4f8fdb53d768.png)
but what State of Texas data source doesn't provide you is demographic information :is particular county wealthy is it predominantly hispanic or is it predominantly caucasian ,etc here comes the role of  **the second data source** https://data.census.gov/cedsci/** the u.s federal government** and in particular the** u.s census bureau** which provides you that information  **completely free of charge** and it is awesome place to get data from by the way, **demographic factors** i think associate highly with cosmetologist profession are **racial makeup** , **economic state** and **educational status**
 u.s census bureau website has also filters on data , i found that the most appropriate **granularity of location** is to be** by counties** in texas state "if you don't know united states encompasses 50 states each one of them encompasses counties)
![image](https://user-images.githubusercontent.com/84546354/155851977-af57c049-6093-4073-be13-6611244b5256.png)
and filtered data by last 5 years from **2018** 
## * exporting data into sql server
tables were in csv format and techniques used to export them were s**ql server export and import wizard** and **bulk insert** statement



