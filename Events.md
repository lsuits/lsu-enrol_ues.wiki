The CPS enrollment module fires off several events that can be handled by outside blocks and modules. This is particularly useful for maintaining database integrity or anything else:

* __User Events__
 * `user_created`
 * `user_updated`: only Moodle fields ... this excludes meta information
 * `user_enrolled`
 * `user_unenrolled`

* __Role Events__
 * `role_assigned`
 * `role_unassigned`

* __Course Events__
 * `course_created`

* __Group Events__
 * `groups_group_created`
 * `groups_group_deleted`
 * `groups_member_added`
 * `groups_member_removed`

* __Custom Events__
 
 * `cps_semester_process`: handle a `cps_semeseter` object
 * `cps_course_process`: handle a `cps_course` object
 * `cps_section_process`: handle a `cps_section` object
 * `cps_teacher_process`: handle a `cps_teacher` object
 * `cps_student_process`: handle a `cps_student` object
 * `cps_teacher_release`: handle a `cps_teacher` object
 * `cps_student_release`: handle a `cps_student` object
 * `cps_primary_change`: handle a collection containing a `section`, `old_teacher` and `new_teacher`, which is a `cps_section` and `cps_teacher` objects.
 * `cps_teacher_enroll`: handle a collection containing a `teacher` and `section`, which is a `cps_teacher` object and a `cps_section`, respectively.
 * `cps_student_enroll`: handle a collection containing a `student` and `section`, which is a `cps_student` object and a `cps_section`, respectively.
 * `cps_teacher_unenroll`: opposite of enroll
 * `cps_student_unenroll`: opposite of enroll
 * `cps_course_create`: denotes this course was created by CPS
 * `cps_group_emptied`: denotes that the group was emptied as a result of a section drop or something similar
 * `cps_course_severed`: This event is fired when a course in Moodle will be dropped from automatic enrollment: when a section that was marked as pending, and has a valid idnumber.
