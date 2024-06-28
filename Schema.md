## all strings unless mentioned otherwise

User
- userId (pk) (generated at signup)
- name
- email

JobApplication 
- id (pk) (generated at entry)
- position
- company
- url
- date_applied (timestamp)
- status
- owner (fk to userId from user table)
- pay (float?)
- pay_currency
- notes

JobApplicationUpdate
- id (fk to id on job application table)
- new_status
- date_created (time_stamp)

