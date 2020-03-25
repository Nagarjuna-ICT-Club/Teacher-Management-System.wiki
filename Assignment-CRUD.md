## Welcome to the Teacher-Management-System wiki!✌✌

In the Assignment CRUD teacher can:
* `Create Assignment`
* `Read Assignment`
* `Delete Assignment`
* `Update Assignment`

***

### 1. Create Assignment:📑
**API:** `/api/teacher/assignments/new-assignment`<br/>

**Note:** 
* This must be used when authentication is added -> `const assigned_by = req.userID;`,
* On the attached files [Google Drive](https://www.google.com/drive/) link is shared,
* On the deadline, date is assigned in string format from date picker,
* Mainly teacher `_id` is imported from request and is used everywhere,
* On `assigned_to`, `_id` of group, semester, student is used,
* Subject is also a `subject_id`

***

### 2. Read Assignment:👀
**API:** `/api/teacher/assignments/assignments`<br/>

**Note:** 
* Assignments are listed according to their `subject_id`, which means list of assignments are of same subject

***

### 3. Update Assignment:⛑
**API:** `/api/teacher/assignments/update-assignment`<br/>

**Note:** 
* This must be used when authentication is added -> `const updated_by= req.userID;`,
* Assignments are updated according to their `assignment_id`, which means list of assignments are of same subject,
* Only `title, description, attached_files, deadline` can be updated

***

### 4. Delete Assignment:❌
**API:** `/api/teacher/assignments/delete-assignment`<br/>

**Note:** 
* Assignments are deleted using their `_id`

***

## **Author**: Sangya Sherpa😎
`facebok`: [sangya.sherpa.10](https://www.facebook.com/sangya.sherpa.10)<br/>
`instagram`: [_.sangya._](https://www.instagram.com/_.sangya._)<br/>
`github`: [sangya2058](https://github.com/Sangya2058)