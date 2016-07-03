
***
# Database Design

***

## Student  
**id**|varchar(20)|PK  
:-:|:-:|:-:
**name**|varchar(16)|NN UQ  
**password**|varchar(16)|NN  
**department_id**|int|NN  
**department_name**|varchar(20)|NN  
**class_id**|varchar(16)|NN  

***

## Admin
**id**|varchar(20)|PK  
:-:|:-:|:-:
**name**|varchar(16)|NN UQ  
**password**|varchar(16)|NN  


***
## Teacher
**id**|varchar(20)|PK  
:-:|:-:|:-:
**name**|varchar(16)|NN UQ  
**password**|varchar(16)|NN  
**department_id**|int|NN  