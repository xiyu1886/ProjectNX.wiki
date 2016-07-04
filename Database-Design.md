
***
# Database Design

***

## Student  
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK  
name|varchar(16)|NN  
password|varchar(16)|NN  
department_id|int|NN  
department_name|varchar(20)|NN  
class_id|varchar(16)|NN  

***

## Admin
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK  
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
id|varchar(20)|PK  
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
id|varchar(20)|PK  
course_id|varchar(20)|NN FK(Course)
status|boolean|NN
max_member|int|NN  
manager|varchar(20)|NN FK(Student)  

***
## Student_Group
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK
student_id|varchar(20)|NN FK(Student)
group_id|bigint|NN FK(Group)


***
## Teacher_course
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK
teachaer_id|int|NN FK(Teacher)  
course_id|varchar(20)|NN FK(Course)  

***
## Student_course
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK
student_id|varchar(20)|NN FK(Student)
course_id|varchar(20)|NN FK(Course)

***
## Homework
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:  
id|varchar(20)|PK
course_id|varchar(20)|NN FK(Course)
max_score|int|NN
start_time|timestamp|NN
deadline|timestamp|NN


***


## Student_homework
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK
student_id|varchar(20)|NN FK(Student)
course_id|varchar(20)|NN FK(student)
file_path|varchar(100)|NN  
score|int|NN initial=0   
homework_id|bigint|NN FK(Homework)


***
## Group_homework
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK
student_id|varchar(20)|NN FK(Student)
group_id|int|NN FK(Student)  
course_id|varchar(20)|NN FK(Course)  
file_path|varchar(100)|NN
score|int|NN   initial=0
homework|bigint|NN FK(Homework)

***
## Resource
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK
teacher_id|int|NN FK(Teacher)
course_id|varchar(20)|NN FK(Course)
path|varchar(100)|NN
