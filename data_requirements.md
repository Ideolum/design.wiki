# Data base requeriments   

FR C.1 Insert a card:   
 Input: By user. Insert a new card. 
 DB: Write requeriment WRC.1
 Output: _id, number of card
 
 RDI C.1:  Requeriment of data input 
 
 - String: title   
 - String: main quote  
 - String: context quote  
 - \[ String \]:categories  
 - \[ String \]: authors  
 - \[ String \]: sources  
-  \[ number \]: relations (relation with others card)   
  
 RDW  C1: Requeriment of data write 
 
  Number: _id
  Date: time
  
  (And RDI C.1)
  
  
FR C2 List cards   

Implement an AND search, where the field are: 


- title  
- quote   
- categories  
-  sources  
- relations  
- date (with option of time as a consult 

Categories is the only one that the words must be exactly the same. 


FR C3: Modification of data. 

- Insert the _id to find a card  
-  Change re-writing the new data  





