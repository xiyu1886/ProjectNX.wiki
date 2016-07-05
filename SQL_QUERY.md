## 通过一个学生的ID查询此学生的所有课程  
SELECT course.* FROM (  
    SELECT * FROM student_course  
    WHERE student_id = ?(student_id)  
)AS course_list INNER JOIN course  
ON course_list.course_id = course.id  
  
##通过一个课程找到其任课教师
SELECT user.name FROM(  
    SELECT * FROM teacher_course  
    WHERE course_id = ?  
)AS teacher_list INNER JOIN user  
ON teacher_list.teacher_id = user.id 

## 通过一个学生和作业任务找到此学生的作业  
SELECT * FROM homework  
WHERE task_id = ? AND student_id = ?  

##通过一个学生和作业任务找到此学生的组作业  
SELECT homework.* FROM   
student_group INNER JOIN homework  
ON student_group.group_id = homework.group_id  
WHERE student_group.student_id =? AND homework.task_id = ?  
