Welcome to the fiaca wiki!

Fiaca finnish discussion wiki [here](https://github.com/velhonoja/fiaca/wiki/Fiaca-suomenkielinen-keskustelu).


Planning howto do database tables
- Users - table
- Areas - table
- Tasks - table
- Assignments - table, connects user, area and task together, has startdate and enddate fields

If "enddate" is not set assignment is considered "Active" and user connected to this assignment is considered to "have" this area. 

If all assignments related to area have "enddate" and thus are "inactive" then area is considered "free". Also if many different task-types are defined then it should be possible to manage active/inactive and free/assigned status separately for each task-type.


