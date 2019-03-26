# Tables
***


|№|Name|Description|
|-|----|-----------|
|1|Accounts| The table contains information about accounts stored in the database. The fields of the table describe personal information, such as: UID-personal unique identifier of the user and his Name.|
|2|Call_forwarding|The table contains information about the directions of calls that were made in the system. The table has two fields: FROM-the number from which the call was made, TO - the number to which the call was made.|
|3|Call_logs|This table is the most informative in the whole system. This table stores all data on calls made in all directions (incoming and outgoing). The fields of this table store the following data: Call_id-a unique call number, Call_dir-the direction of the call (incoming or outgoing), From - the number from which the call was made, To - the number to which the call was made, UID - a unique user ID, Timestamp_start - the start time of the call, Timestamp_end - the end time of the call.|
|4|Numbers|This table contains information about user numbers. Here you can see the connection between the UID - a unique identifier of the user and his phone number.|
|5|Rates|This table describes the cost of each type of conversation, there are records of the following type: ID, the cost of the conversation, a description of the type of conversation.|

# System
***
This database is designed to store information about the calls of users in the system. Data in such a system displays information about all incoming and outgoing calls made within the system and beyond. Such data organization can be used in corporate communications in office systems, call centers, support services, online shopping service systems. Such a system allows you to track the most active users, to calculate the cost of conversations depending on their type or for a specific user.

# User Stories
***
* As a user, I want to know the phone number of my colleagues to make a call.
    * Acceptance criteria:
        * As a user I can see the phone numbers of all colleagues and a list of their names.
        * As a user I can see the phone number of a particular person by his ID.
        * As a user I can see the phone number of a particular person by his name.
    * Error handling:
        * If there are no matches when searching by name or ID, inform the user that no matches were found and prompt for other data.
* As a system Manager, I want to get a report on the workload of employees to assess their performance.
    * Acceptance criteria:
        * As a system Manager, I want to receive the total number of calls over a period of time.
        * As a system Manager, I want to get total call time over a period of time.
        * As a system Manager, I want to get the list of users with the highest number of calls.
        * As a system Manager, I want to get a list of users with the most talk time.
* As a system Manager, I want to receive a report on the cost of calls to analyze the state of the company.
    * Acceptance criteria:
        * As a system Manager, I want to get a call cost report for all employees over time.
        * As a system Manager, I want to get a call expense report for a specific employee.
        * As a system Manager, I want to get a report on the most expensive calls and the employees who made them.
* As a system Manager, I want to receive a report on the distribution of call directions for system analysis.
    * Acceptance criteria:
        * As a system Manager, I want to get a report on the number of incoming calls.
        * As a system Manager, I want to receive a report on the number of outgoing calls.
        * As a system Manager, I want to get a report on the number of outgoing calls within the system .
        * As a system Manager, I want to get a report on the number of outgoing calls outside the system.

# Use Case
***

![](https://github.com/JBezrukova/DINS/blob/master/useCase1.bmp)

