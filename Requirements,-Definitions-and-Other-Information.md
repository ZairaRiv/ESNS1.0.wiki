# 1. Introduction
## 1.1 Purpose
The main purpose of this is to create a school notification system by using a web application that will allow you to be updated during school emergencies, particularly dealing with school shootings. The domain of the website is: ESNS. These requirements are to aid in the development of the web application by providing a proper outline of priorities to be followed during various stages of development.##
## 1.2 Scope
ESNS is meant to be used by students and administrators alike to have the ability to report and track a live shooter. It is also meant to be able to receive live updates and allow special administration. Every user must give basic information for student and admin such as: name, school e-mail, phone number. This will allow the website to push notifications. The server and database must be able to pass location information.
# 2. Description
## 2.1 Product Components
There are three main components to this service: the client, the server and the database.
### 2.1.1 The Client
The client is not just one user, but the web application depends on the input of data from several users to be able to gather crucial information. The information the users are to be reporting is the tracking location for the shooters, and the website counts on multiple reportings of various users in order to be able to locate the perpetrator. It is the client's responsibility to communicate with the server, after they have been notified by the web application via SMS text message and/or e-mail to be aware of the shooter. Students can also have a quick saved link in order to be able to report a shooter.
### 2.1.2 The Server
This component is the intermediary between clients and the database. This software is responsible for processing all requests from all clients, interacting with the database, and then relaying the relevant communications to the proper clients. Particularly the information that the client will be reporting is location of the shooter. The server is always running, listening on a chosen port for incoming TCP packets from clients. A popular language for server-side programming, PHP is chosen to fill this role.
### 2.1.3 The Database
The database stores information for student and admin contact information as well as school information (like address of school and building information). To guide the user to the correct area the website relies on the school information database to locate data. The database chosen to store information is mySQL used with PHP and JSON to pass information to the front-end.
# 3. Requirements
## 3.1 User Requirements
All users (student and faculty alike) are required to provide basic contact information like phone number and e-mail for contacting purposes in case of emergency. Student must have mobile and/or laptop available in order to use the web application.
## 3.2 Functional Requirements

3.2.1 Users need to be able to pull up the website. **Description**: Users need to manually use their phones to type in and get on the website, desktop or mobile phone. **Scenario**: Student is in any place in the school, they hear a gun shot and they should be able to pull out their phone or their laptop and get into the website esns.life

3.2.2 Users shall be able to make a report through the website.
**Description**: User will be able to manually click on the report button. **Scenario**: Once the user has their device out and website open, they can click on report.

3.2.3 The server shall use the user's coordinates to locate the user’s school to narrow down where the user is. **Description**: User has to manually allow location to be grabbed from device. **Scenario**: User is taken to "Find Me" and allows the website to take his/her location

3.2.4 User is directed to a list of report options if they click report. **Description**: User manually chooses options they desire, could be rape, shooting, flooding, grand theft auto, stalking, . **Scenario**: Manually select one of the six options. 

_3.2.4.1._ If student chooses shooting, it will redirect the website to a series of questions. If they choose the active form of this option the old website will be activated from which the user will be allowed to click on the building where they are and where they think that the shooter is present. **Description**: User manually must select building A for location and building B for location of shooter . **Scenario**: I am in the USU so I select the USU for my location, and I select the Henry Madden Library for presumed location of shooting depending on where the gunshots are heard

_3.2.4.1.a._ The website should display the exact location of the shooter on a map with respect to your own location. **Description**: The map will display red for the shooter and green where you are.**Scenario**: You are in the Library, but the shooter is in the USU. The USU will show up in red and the Library in green.

_3.2.4.1.b._ Server must be updated. **Description**: User pushes new report to the website. **Scenario**: Server updates the SQL database, and pushes that information back to the display page.

_3.2.4.1.c._ The server shall send a text message to users with a link of the website and alerting them of a shooter. This step requires a repeat of step 3.2.4.1.a. and 3.2.4.1.b. **Description**: User who has not reported, or needs to update their report via new link can report their location. **Scenario**: You are in the Library, but the shooter is in the USU. The USU will show up in red and the Library in green.

_3.2.4.2._ If student chooses rape, it will redirect to click on red banner on a mobile device to call 9-1-1. **Description**: User finds themselves in an emergency situation they should automatically call 911. **Scenario**: Student finds themselves in North Gym, manually selecting options they should call 9-1-1.

_3.2.4.3._ If student chooses stalking, it will redirect to click on red banner on a mobile device to call 9-1-1. **Description**: User finds themselves in an emergency situation they should automatically call 911. **Scenario**: Student finds themselves in North Gym, manually selecting options they should call 9-1-1.

_3.2.4.4._ If student chooses grand theft auto, it will redirect to click on red banner on a mobile device to call 9-1-1 if situation is active. Otherwise it will lead to a form with information requested by police. **Description**: User finds themselves in non-emergency situation **Scenario**: Student walks to their car located in Parking Lot 1, and finds it missing. Student pulls phone out to report, the questionnaire provided is information police requested. 

_3.2.4.5._ If student chooses stalking as an active mode, it will redirect to click on red banner on a mobile device to call 9-1-1. Otherwise it will lead to a form with information requested by police. **Description**: User finds themselves in non-emergency situation **Scenario**: Student suspects person A has been following them either in person or on social media with malicious intent, they can report this information online.

_3.2.4.6._ If student chooses flooding, it will redirect to click on red banner on a mobile device to call 9-1-1. **Description**: User finds a huge pipe leak or a water flood  **Scenario**: Student finds themselves in a room with a major water leak, they can report directly for this reason. 

# 4. Administrators
4.1  Administrators should manually pull the website up for usage. **Description**: Users need to manually use their phones to type in and get on the website, desktop or mobile phone. **Scenario**: Student is in any place in the school, they hear a gun shot and they should be able to pull out their phone or their laptop and get into the website esns.life

4.2 Admin will be able to click on the "Admin" button located on the homepage. **Description**: Administrator uses their device to click on "Admin" on the main page. **Scenario**: Administrator wants to view the whole map without it being cropped.

4.3 Admin should use their credentials to login to the admin webpage. **Description**: After the first login, system should automatically save their information for quicker login. **Scenario**: User enters username and password and they check their browser settings to save their password and username.

4.4 Admin has access to view multiple schools, different students **Description**: You view a screen with a drop down menu for different schools, and you can type name of a student under student box to find a student at a specific school **Scenario**: Administrator wants to view a student with a common name called John Smith, school needs to be specified in order to find that particular student. 

4.5 Admin has access to a full uncropped map of the campus to view all reports made **Description**: After admin logs in this should be the first thing displayed. **Scenario**: Administrator wants to view the uncropped version of the map that is displayed to the student to view all reports made not just in respect to the user.

4.6 Admin can clear all previous reports in order to reset the server. After they reset server the server should accept new reports after. **Description**: Once the admin clicks on "Clear all reports" the map should no longer display any red or green on the map. **Scenario**: The event is over and no longer needs to display information.

4.7 Administrators can also guide themselves back to the home page **Description**: Administrator wants to display the report page. **Scenario**: Administrator wants to make a new or updated report, or just view contact or about us page.

4.8 Admin can also disable/enable emergency mode. **Description**: Administrator wants to turn or emergency mode to view reports, or turn off reports so no more reports can be made. **Scenario**: Administrator wants emergency mode on the website, which removes the main picture so that it saves space and thus increases time.

4.9 There should be a log out button for administrator page. **Description**: Administrator wants to log out so their admin control is not readily viewable. **Scenario**: Administrator wants to prevent other bystanders from seeing the full map.

4.10 Administrator also has access to view statistics, daily and past gathered information. **Description**: Administrator can check specific statistics like Students Protected, Schools Monitored, 2018 Mass Shootings, Threats Per Day, Year Mass Shooting Deaths, 2018 Injuries. **Scenario**: Administrator wants to report to school the statistics for injuries reported on the website. 

4.11 Users (students and administration) alike should be able to contact the website managers in order to report problems with the website. This should be done via a contact box that will send an actual email to the websites gmail (esns.life@gmail.com) **Description**: Administrator wants to report an issue they previously had with the website. **Scenario**: Administrator couldn't click on report, and wants to report this issue for further inspection in case of other emergencies.

# 5. Performance Requirements
The most important requirement of our whole project is a nonfunctional requirement, the performance. Being a web application wi-fi or mobile data, our web application is carefully coded so that it may waste the least amount of space, thus in case of emergency allowing the fastest amount of packet transfers to the user.

# 6. Additional Requirements
The first requirements to be done are the functional requirements. However, these requirements should also be added over time to allow for a better performing website.

6.1 Administrators should be able to look up a particular student in case of shooting. This should only be allowed during or right after an emergency. **Description**: Administrator wants to view student named "X" last name "Y" **Scenario**: Administrator should be able to search the last reported whereabouts of "Y, X"

6.2 Families registered should also have access to see where their particular student is – only in case of an actual shooting taking place. Otherwise access will be denied. **Description**: Family member wants to search student "Alabama, Arkansas" during an emergency. **Scenario**: Shooting is taking place and Mom wants to know if Arkansas is okay, they should be able to search and located her daughter.

6.3 Students not on campus will not be allowed to make any reports. **Description**: Student not on campus will be allowed to directly view map, but not make any reports. **Scenario**: Student is at home, and receives a notification. They should not be allowed to make any reports by disabling their report button.

6.4 Users will be allowed to ask for medical help. **Description**: Student should be allowed to ask for medical help if they or someone else is injured as long as they know their location. **Scenario**: Student is injured during the event and needs a paramedic. They or someone else should be able to request an ambulance.

# Website Purpose
## Purpose 1.1
The main purpose of this website is to be able to quickly locate shooter in case of a school emergency. The website will track the perpetrator by gathering information from students and administrator alike. The purpose of the map tracking the shooter is to cut down time needed to find the perpetrator.
## Purpose 1.2
While the main purpose of the website is to be able to track shooter, it can also be used for other emergencies. The website also comes with a "Report Else" feature that allows you to anonymously report other incidents, like domestic abuse or an emergency that already happened. This feature works a little different than the "Report" button.
Main Map
The main map is shown on the first website, ESNS.life. This map is what allows other students to view where the shooter is. Red dots will be shown on the building(s) where reports are being made, where each dot represents a report done by a student. The more dots the more likely the shooter is in that building or surrounding areas.

Anonymity

Students will be anonymous

Defining Users

Students are considered those who are actively attending the school. This does not count in past students or students who are accepted, but not yet enrolled. Administrators are also allowed to see this information, and have more access than students do. Administrators count as any counting faculty member working at Fresno State.

Reports
Reports can be made by various ways. One way is for the student to directly report by clicking report button that will automatically send the information to be processed without being obvious to the perpetrator. This will send a report out to admin to look over and to notify the police. Once police are notified, other students and administrators will also be notified and the location of danger will also be shown to the student. Reports can also be made by the administrators, where the administrators follow a procedure similar to that of the student. Again, once police are notified students and administrators alike will be notified via text message and e-mail that there is a shooter present along with a link to the website.
Likewise, it should be noted that all the report options have an emergency and non-emergency format that is reached via a questionnaire asked to the user. This helps determine if you are in a situation where you should be calling 9-1-1 instead of using the website. For a non-emergency mode it helps with the collection of data, in a manner that is easier to store and give to the police. To determine an ACTIVE scenario if you are in danger or being hurt immediately you are to call 9-1-1 immediately. The purpose of the website is NOT to replace 9-1-1 but rather to help law enforcement and students in case of emergency situations. Even with the added report options the main feature of the website continues to be the shooting report option, as it can help locate a shooter during an emergency mode. 

For additional reporting options, some data gathering will be made for the benefit of the victim. That is to say, it will try to inflict the least damage on an already traumatic event. For example, rape will be coded in a way that soothes the user and tries to minimize PTSD.
