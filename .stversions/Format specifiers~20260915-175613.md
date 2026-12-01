 What is this  => print(f"something{anything}")
[ !example:]
 a=3245
 print(f"a is equal {a})  ==> a is equal 3245

==WE CAN MIX IT FOR OUR DECISION==
------------------------------------------------------------------------

## 1- :.(number)f     =  Decide how many number write after dot
`price1 = 3.232234`                                                                  **Note:**
`price2 = 3463.2423409`                                                         Number before f decide how          `price3 = 3094.4`                                                                      number write after dot!
`print(f"Price1 is {price1}:.2f)`   ==>Price1 is 3.23         
`print(f"Price2 is {price2}:.2f)` ==>Price2 is 3463.24 
`print(f"Price3 is {price3}:.2f)` ==>Price3 is 3094.40

## 2- :(number)     =  Create space
`price1 = 3.232234`                                                                 
`price2 = 3463.2423409`                                                         
`price3 = 3094.4`                                                                    
`print(f"Price1 is {price1}:10)`   ==>Price1 is   3.232234         
`print(f"Price2 is {price2}:10)` ==>Price2 is 3463.24234 
`print(f"Price3 is {price3}:10)` ==>Price3 is     3094.4

**IT GIVES 10 SPACES ALL OF THEM**

------------------------------------------------------------------------
`price1 = 3.232234`                                                                  
`price2 = 3463.2423409`                                                         
`price3 = 3094.4`                                                                      
`print(f"Price1 is {price1}:010)`   ==>Price1 is 003.232234         
`print(f"Price2 is {price2}:010)` ==>Price2 is 3463.24234
`print(f"Price3 is {price3}:010)` ==>Price3 is 00003094.4

**IT GIVES 10 SPACES ALSO BUT IT FILLS EMPTY PLACES WITH ZERO(OR ANOTHER NUMBER)

------------------------------------------------------------------------
## 3- :<    =  Left justify
`price1 = 3.232234`                                                                 
`price2 = 3463.2423409`                                                         
`price3 = 3094.4`                                                                    
`print(f"Price1 is {price1}:<10)`   ==>Price1 is 3.232234         
`print(f"Price2 is {price2}:<10)` ==>Price2 is 3463.24234 
`print(f"Price3 is {price3}:<10)` ==>Price3 is 3094.4

## 4- :>    =  Right justify
`price1 = 3.232234`                                                                 
`price2 = 3463.2`                                                        
`price3 = 3094.4`                                                                    
`print(f"Price1 is {price1}:>10)`   ==>Price1 is   3.232234         
`print(f"Price2 is {price2}:>10)` ==>Price2 is       3463.2
`print(f"Price3 is {price3}:>10)` ==>Price3 is       3094.4

## 5- :^     =  Center allingment
`price1 = 3.232234`                                                                 
`price2 = 3463.2`                                                      
`price3 = 3094.4`                                                                    
`print(f"Price1 is {price1}:^10)`   ==>Price1 is    3.232234         
`print(f"Price2 is {price2}:^10)` ==>Price2 is     3463.2 
`print(f"Price3 is {price3}:^10)` ==>Price3 is     3094.4
## 6- :+     =  Use plus sign to indicate positive number
`price1 = 3.232234`                                                                 
`price2 = -3463.2`                                                        
`price3 = 3094.4`                                                                    
`print(f"Price1 is {price1}:+)`   ==>Price1 is +3.232234         
`print(f"Price2 is {price2}:+)` ==>Price2 is -3463.24234 
`print(f"Price3 is {price3}:+)` ==>Price3 is +3094.4

## 7- :     =  Insert space after positive number
`price1 = 3.232234`                                                                 
`price2 = -3463.2`                                                        
`price3 = 3094.4`                                                                    
`print(f"Price1 is {price1}: )`   ==>Price1 is  3.232234         
`print(f"Price2 is {price2}: )` ==>Price2 is -3463.24234 
`print(f"Price3 is {price3}:` ) ==>Price3 is 3094.4
## 8- :,     =  comma seperator
`price1 = 3000.2`                                                                 
`price2 = -3463.2`                                                        
`price3 = 3094.4`                                                                    
`print(f"Price1 is {price1}:,)`   ==>Price1 is 3,000.2         
`print(f"Price2 is {price2}:,)` ==>Price2 is 3,463.24234 
`print(f"Price3 is {price3}:,)` ==>Price3 is 3,094.4







