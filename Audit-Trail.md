# Defination
* An Audit Trail is a record/log that stores the history of user activities in the Oracle Database.
It keeps track of who did what, when, on which object, and whether the action was successful or failed.

# Function of Audit Trail

* Tracking User Activities
> Which user performed which action.
* Security Monitoring
> To detect unauthorized or suspicious access.
* Accountability
> Helps identify which user changed or accessed critical data.
* Compliance / Policy Requirements
> Many organizations must maintain audit logs for legal and security standards.
* Troubleshooting and Investigation
> If something goes wrong, you can trace the source.


# Information Stored in Audit Trail


* User Name -- Which user performed the action
* Timestamp -- Date and time of the action
* Action Type -- SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, etc.
* Object Name -- Which table/view was accessed or modified
* Schema Name -- Owner of the object
* Execution Result -- Success or failure
* SQL Text -- The actual query executed
* Session ID -- Unique session number
* IP / Host / Terminal -- System from where the action was performed


# Why Audit Trail is Important


<html>
<body>
<!--StartFragment--><html><head></head><body>
Reason | Purpose
-- | --
Security | Detect unauthorized access or misuse
Accountability | Helps prove who performed a change
Data Protection | Prevents data tampering without trace
Compliance | Required by ISO, PCI-DSS, Banking & Government
Forensics | Useful during investigations and data recovery

</body></html><!--EndFragment-->
</body>
</html>



