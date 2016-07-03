
***
# Database Design

***

## Student  
**属性名**|**数据类型**|**约束**
:-:|:-:|:-:
id|varchar(20)|PK  
name|varchar(16)|NN UQ  
password|varchar(16)|NN  
department_id|int|NN  
department_name|varchar(20)|NN  
class_id|varchar(16)|NN  

***

## Admin
**属性名**|**数据类型**|**约束**
:-:|:-:|:-:
id|varchar(20)|PK  
name|varchar(16)|NN UQ  
password|varchar(16)|NN  


***
## Department
**属性名**|**数据类型**|**约束**
:-:|:-:|:-:
id|int|PK  
name|varchar(16)|NN UQ  


***
## Teacher
**属性名**|**数据类型**|**约束**
:-:|:-:|:-:
id|varchar(20)|PK  
name|varchar(16)|NN UQ  
password|varchar(16)|NN  
department_id|int|NN FK(department)  


***
## Course
**属性名**|**数据类型**|**约束**
:-:|:-:|:-:
id|varchar(20)|PK  
name|varchar(16)|NN UQ  
department_id|int|NN FK(department)

***
## Group
**属性名**|**数据类型**|**约束**
:-:|:-:|:-:  
id|varchar(20)|PK  
course_id|varchar(20)|FK(course)
status|boolean|NN
