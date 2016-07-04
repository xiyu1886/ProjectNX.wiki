## 通过一个学生的ID查询此学生的所有课程  
'sql.py'
'''python
SELECT course.* FROM (  
    SELECT * FROM student_course  
    WHERE student_id = id  
)AS course_list INNER JOIN course  
ON course_list.course_id = course.id  
'''