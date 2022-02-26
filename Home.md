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

***

# 3.data cleaning
## * filtering unwanted columns
there were really many columns that wouldn't be useful for analysis 
![image](https://user-images.githubusercontent.com/84546354/155853437-f50fc567-3b21-4692-8b1d-4fde71582be8.png) 
![image](https://user-images.githubusercontent.com/84546354/155853474-6f589cb9-f6a9-40aa-b231-b34f4a75d32a.png)


##  * cleaning strings
examples :
![image](https://user-images.githubusercontent.com/84546354/155852557-3f7c2d6c-b366-4721-abc1-8c774cd9bc82.png) 
![image](https://user-images.githubusercontent.com/84546354/155852586-d941d575-b81b-4226-a1a0-374b916761d2.png)
## *  handling null values
there were COUNTY's null values and they have been handled by replacing their values to their nearest values using **lead()** and **coalesce()**
##  * handling duplicated values
there were 6 duplicated values in county column in all tables except only one table 
![image](https://user-images.githubusercontent.com/84546354/155852932-22c86259-448c-48d0-8886-985b1c7f1ef0.png)

i searched google with these two names to check first whether there are actually counties in texas or not , and i found that there are 6 counties start with these names "jim" , "san",, when i searched the table with no duplicates with the 6 correct names i actually found them there

![image](https://user-images.githubusercontent.com/84546354/155853045-7b4aed11-7bd5-4fee-abcc-fdd8dd78a51c.png)

the problem was data provided population but for these duplicated values not for the original values , by googling it ,i could find total population per every county of them and compare them with values i have

![image](https://user-images.githubusercontent.com/84546354/155854272-58220b20-0264-409e-9cf5-f8cbdecd0e86.png)
 
you can check code for the detailed way i used to handle this issue.

## * handling similar strings
there weren't similar strings