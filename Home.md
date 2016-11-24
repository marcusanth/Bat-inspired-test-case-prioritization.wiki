Bat-inspired test case prioritization algorithm was developed by C# and PEX. 

You can use this algorithm with your test cases where faults and their triggers are determined.

In the project, practitioners can compute average percentage of fault detection

Example test cases:
 

Test No	str1	str2	result	Exception	Message
1	null	null		NullReference	Object set not to set...
2	""	null	0		
3	"\0"	null		NullReference	Object set not to set...
4	"\0"	"\0"	1		
5	"\u0001"	"\0"	0		
