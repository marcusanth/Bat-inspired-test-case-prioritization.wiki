Bat-inspired test case prioritization algorithm was developed by C# and PEX. 

You can use this algorithm with your test cases where faults and their triggers are determined.

In the project, practitioners can compute average percentage of fault detection


The project has been uploaded to code page as batAlgorithm.rar. 
First, the population is generated via InitializePopulation.
![](https://raw.githubusercontent.com/marcusanth/Bat-inspired-test-case-prioritization/master/bat.png)



Prioritized test cases emerge as



![](https://raw.githubusercontent.com/marcusanth/Bat-inspired-test-case-prioritization/master/bat2.png)
	
Remove 'T' characters from prioritized test cases in order to compute APFD.

![](https://raw.githubusercontent.com/marcusanth/Bat-inspired-test-case-prioritization/master/bat3.png)

Last, APFD are saved to the file 



![](https://github.com/marcusanth/Bat-inspired-test-case-prioritization/blob/master/bat4.png?raw=true)

If you miss removing blank lines, a failure occurs:



![](https://github.com/marcusanth/Bat-inspired-test-case-prioritization/blob/master/error.png?raw=true)