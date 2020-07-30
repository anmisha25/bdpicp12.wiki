## Import the dataset as a csv file and create data framesdirectly on import then create graph out of the data frame created.
we created graphs using those edges and vertices.
![](https://github.com/anmisha25/bdpicp12/blob/master/1.PNG)
![](https://github.com/anmisha25/bdpicp12/blob/master/2.PNG)
![](https://github.com/anmisha25/bdpicp12/blob/master/3.PNG)
![](https://github.com/anmisha25/bdpicp12/blob/master/4.PNG)
![](https://github.com/anmisha25/bdpicp12/blob/master/5.PNG)
![](https://github.com/anmisha25/bdpicp12/blob/master/6.PNG)
![](https://github.com/anmisha25/bdpicp12/blob/master/7.PNG)
![](https://github.com/anmisha25/bdpicp12/blob/master/8.PNG)
## Concatenate chunks into list & convert to DataFrame
The lat and long columns in the data are concatenated  and then are  converted to dataframe using the lit method.
![](https://github.com/anmisha25/bdpicp12/blob/master/9.PNG)
## Remove dupicates
We have removed the duplicates using the method dropDuplicates method however the data doesn't have any duplicates.
![](https://github.com/anmisha25/bdpicp12/blob/master/10.PNG)
##Naming the columns
We have used the withColumnRenamed method which takes two arguments existing name and new name that we need to change.
![](https://github.com/anmisha25/bdpicp12/blob/master/11.PNG)
## Motif Findings
### We can find the structural pattern of the graph using the Motif findings.We have found the pattern which have the edges in Bi-directional that is  from a to b and  b to a.
![](https://github.com/anmisha25/bdpicp12/blob/master/12.PNG)
stateful Query
We have found the edges that have the duration > 500 between the Source and Destination stations.
![](https://github.com/anmisha25/bdpicp12/blob/master/13.PNG)
## SubGraph
### We Create a new graph by applying some filters on vertices and edges like stations that have dockcount of > 25 and trips that have duration of > 500.
![](https://github.com/anmisha25/bdpicp12/blob/master/14.PNG)
![](https://github.com/anmisha25/bdpicp12/blob/master/15.PNG)
![](https://github.com/anmisha25/bdpicp12/blob/master/16.PNG)

