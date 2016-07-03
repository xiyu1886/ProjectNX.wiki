
***
# Database Design

***

## Student  
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK  
name|varchar(16)|NN UQ  
password|varchar(16)|NN  
department_id|int|NN  
department_name|varchar(20)|NN  
class_id|varchar(16)|NN  

***

## Admin
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|int|PK  
name|varchar(16)|NN UQ  
password|varchar(16)|NN  


***
## Department
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|int|PK  
name|varchar(16)|NN UQ  


***
## Teacher
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|int|PK  
name|varchar(16)|NN UQ  
password|varchar(16)|NN  
department_id|int|NN FK(Department)  


***
## Course
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK  
name|varchar(16)|NN UQ  
department_id|int|NN FK(Department)

***
## Group
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|int|PK  
course_id|varchar(20)|NN FK(Course)
status|boolean|NN
max_member|int|NN  


***
## Teacher_course
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|int|PK
teachaer_id|int|NN FK(Teacher)  
course_id|varchar(20)|NN FK(Course)  

***
## Student_course
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|int|PK
student_id|varchar(20)|NN FK(Student)
course_id|varchar(20)|NN FK(Course)

***


## Student_homework
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|bigint|PK
student_id|varchar(20)|NN FK(Student)
course_id|varchar(20)|NN FK(student)
file_path|varchar(100)|NN  
score|int|NN  


***
## Group_homework
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|bigint|PK
student_id|varchar(20)|NN FK(Student)
group_id|int|NN FK(Student)  
score|int|NN  


***
## Resource
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|bigint|PK
teacher_id|int|NN FK(Teacher)
course_id|varchar(20)|NN FK(Course)
path|varchar(100)|NN
