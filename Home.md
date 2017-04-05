Welcome to the Guardium wiki!

Component 0 : Installation requisites.
The scripts are written for Python 3 with libraries of Data science : pandas, numpy etc...

Component 1 : Guardium Inventory. 
This is the .sql file. It contains the Schema of a Database, tested on MySQL. It have some test data but the test data are in another script I'll upload later. It's nice to take it under a MySQL tool to see it in a more graphical and friendly way. You can create the Database just by sourcing the script into MySQL. A this stage there is no procedure to upload data (in progress)

Component 2: Analysis of the Aggregation Archive Log(AAL) for the collector daily load. 
The idea is to track the variations of daily load per collector and to compare loads among collectors. It should be used to determine overload and underloaded collectors and define a strategy to balance better the environment. An initial script to reformat the AAL must be run first. That initial script is not uploaded yet. I'll do that later.

Component 3: Analysis of the Enterprise Buffer Usage Monitor report (entBUM)
In progress. Contains graphs.