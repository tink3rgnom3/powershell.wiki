## Create New User - Office 365 AD Synced
**FirstName** - Self-explanatory<br/>
**LastName** - Self-explanatory<br/>
**Username** - Set this to the company's conventions (e.g., first initial + last name, first name only, etc.). This is most useful if another user already exists in the domain.<br/>
**EmailDomain** - Enter the desired e-mail domain. Useful for clients with multiple domains.<br/>
**Passwd** - Self-explanatory. Enter a default password. I will try to implement a random password feature in the future if this is blank.<br/>
**Description** - fills in the description field in Active Directory. This is also used for the Job Title field.<br/>
**Department** - fills in the department field in AD.<br/>
**UserToCopy** - Enter the AD username of a user whose groups will be copied onto the new user.<br/>
## User Offboarding  - Office 365 AD Synced
**FirstName** - Self-explanatory. _Fill in exactly what it says on their AD account_. If it reads "Mary Ann" and you enter Mary, the script may fail to find the user or target the wrong person.<br/>
**LastName** - Self-explanatory. Same warning as above.<br/>
**ForwardingAddress** - Enter the full e-mail address of user to receive forwarded messages.<br/>
## Create New User - Premises Exchange
**FirstName** - Self-explanatory<br/>
**LastName** - Self-explanatory<br/>
**Username** - Set this to the company's conventions (e.g., first initial + last name, first name only, etc.). This is most useful if another user already exists in the domain.<br/>
**Passwd** - Self-explanatory. Enter a default password. I will try to implement a random password feature in the future if this is blank.<br/>
**Description** - fills in the description field in Active Directory. This is also used for the Job Title field.
**Department** - fills in the department field in AD<br/>
**UserToCopy** - Enter the AD username of a user whose groups will be copied onto the new user.<br/>
## User Offboarding  - Premises Exchange
**FirstName** - Self-explanatory. _Fill in exactly what it says on their AD account_. If it reads "Mary Ann" and you enter Mary, the script may fail to find the user or target the wrong person.<br/>
**LastName** - Self-explanatory. Same warning as above.<br/>
**ForwardingAddress** - Enter the full e-mail address of user to receive forwarded messages.<br/>