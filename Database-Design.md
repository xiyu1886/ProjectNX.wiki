
***
# Database Design

***

## User  
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK  
name|varchar(16)|NN  
password|varchar(16)|NN  
department_id|int|
department_name|varchar(20)|
class_id|varchar(16)|
character|int|NN (1,2,3)|1:学生 2:教师 3:教务 


***
## Department
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|int|PK  
name|varchar(20)|NN UQ  


***
## Course
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK  
name|varchar(16)|NN UQ  
department_id|int|NN FK(Department)
year|int|NN
semester|int|NN|1:秋季 2：春季 3：夏季
start_time|int|NN|周次
end_time|int|NN|周次
postition|varchar(45)|
schedule|varchar(45)|上课时间
category|boolean|NN|是否为组队课程
description|varchar(100)| |课程描述


***
## Group
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK  
course_id|varchar(20)|NN FK(Course)
status|boolean|NN
max_member|int|NN  
manager_id|varchar(20)|NN FK(User)  

***
## Student_Group
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK
student_id|varchar(20)|NN FK(User)
group_id|varchar(20)|NN FK(Group)


***
## Teacher_course
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK
teachaer_id|int|NN FK(User)  
course_id|varchar(20)|NN FK(Course)  

***
## Student_course
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK
student_id|varchar(20)|NN FK(User)
course_id|varchar(20)|NN FK(Course)

***
## Task
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:  
id|varchar(20)|PK
course_id|varchar(20)|NN FK(Course)
teacher_id|varchar(20)|NN FK(User)
description|varchar(512)|
max_score|int|NN
start_time|timestamp|NN
deadline|timestamp|NN
istext|boolean|NN|是否是文本类作业
category|boolean|NN|是否是组队作业


***


## Student_homework
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK
student_id|varchar(20)|NN FK(User)
course_id|varchar(20)|NN FK(Course)
file_path|varchar(100)| 
score|int|NN initial=0   
homework_id|bigint|NN FK(Task)  
text|varchar(512)| |


***
## Group_homework
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK
student_id|varchar(20)|NN FK(User)
group_id|int|NN FK(Student)  
course_id|varchar(20)|NN FK(Course)  
file_path|varchar(100)|
score|int|NN   initial=0
homework|bigint|NN FK(Task)
text|varchar(512)| |


***
## Resource
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(20)|PK
father_id|varchar(20)|FK(Resource)|
name|varchar(45)|NN|
lastchange|timestamp|NN
teacher_id|int|NN FK(User)
path|varchar(100)|NN
isfolder|boolean|NN


***
## message
**属性名**|**数据类型**|**约束**|**注释**
:-:|:-:|:-:|:-:
id|varchar(45)|PK
receiver_id|varchar(20)|NN FK(User)
text|varchar(100)|NN
time|timestamp|NN
status|boolean|NN|True:已读 False:未读