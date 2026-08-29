# Week 3: User and Group Management in Linux

## Lab Objectives Completed
* **User Management:** Created standard user accounts (`student2`, `faculty2`, `student4`) and added descriptive comments using the `adduser` and `usermod` commands.
* **Group Configurations:** Generated dedicated security groups (`labusers`, `facultygrp`, `studentgrp`) and assigned users to their respective groups.
* **Access Control:** Configured directory ownership using `chown` and applied strict permissions using `chmod`.

## Scenario Verification (Data Isolation)
* **Faculty Access:** Granted the faculty group full **read and write** permissions (`770`) to the `/facultydata` directory. File creation tests were successful.
* **Student Restrictions:** Restricted the student group to **read-only** access (`750`) for the `/studentdata` directory. Unauthorized file creation tests correctly resulted in a "Permission denied" error.

*Note: The Windows Server portion of the lab guide was skipped per the instructor's classroom directive.*