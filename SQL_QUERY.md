## 通过一个学生的ID查询此学生的所有课程  
SELECT course.* FROM (  
    SELECT * FROM student_course  
    WHERE student_id = ?(student_id)  
)AS course_list INNER JOIN course  
ON course_list.course_id = course.id  
  
##通过一个课程找到其任课教师
SELECT teacher.name FROM(  
    SELECT * FROM teacher_course  
    WHERE course_id = ?  
)AS teacher_list INNER JOIN teacher
ON teacher_list.teacher_id = teacher.id