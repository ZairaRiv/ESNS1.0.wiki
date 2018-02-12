# **1. Introduction**
## **1.1 Purpose**
The main purpose of this is to create a school notification system by using a web application that will allow you to be updated during school emergencies, particularly dealing with school shootings. The domain of the website is: [ESNS](esns.life). These requirements are to aid in the development of the web application by providing a proper outline of priorities to be followed during various stages of development.## 

## **1.2 Scope**
ESNS is meant to be used by students and administrators alike to have the ability to report and track a live shooter. It is also meant to be able to receive live updates and allow special administration. Every user must give basic information for student and admin such as: name, school e-mail, phone number. This will allow the website to push notifications. The server and database must be able to pass location information.

# **2. Description**
## **2.1 Product Components**
There are three main components to this service: the client, the server and the database. 

### **2.1.1 The Client**
The client is not just one user, but the web application depends on the input of data from several users to be able to gather crucial information. The information the users are to be reporting is the tracking location for the shooters, and the website counts on multiple reportings of various users in order to be able to locate the perpetrator. It is the client's responsibility to communicate with the server, after they have been notified by the web application via SMS text message and/or e-mail to be aware of the shooter. Students can also have a quick saved link in order to be able to report a shooter. 

### **2.1.2 The Server**
This component is the intermediary between clients and the database. This software is responsible for processing all requests from all clients, interacting with the database, and then relaying the relevant communications to the proper clients. Particularly the information that the client will be reporting is location of the shooter. The server is always running, listening on a chosen port for incoming TCP packets from clients. A popular language for server-side programming, PHP is chosen to fill this role.

### **2.1.3 The Database**
The database stores information for student and admin contact information as well as school information (like address of school and building information). To guide the user to the correct area the website relies on the school information database to locate data. The database chosen to store information is mySQL used with PHP and JSON to pass information to the front-end. 

## **3. Requirements**
## **3.1 User Requirements**
All users (student and faculty alike) are required to provide basic contact information like phone number and e-mail for contacting purposes in case of emergency. 
Student must have mobile and/or laptop available in order to use the web application. 

## **3.2 Functional Requirements**  
**3.2.1** Users need to be able to pull up the website.
          **Description**: Users need to manually use their phones to type in and get on the website, desktop or mobile
            phone.
          **Scenario**: Student is in any place in the school, they hear a gun shot and they should be able to pull out
           their phone or their laptop and get into the website esns.life

**3.2.2** Users shall be able to make a report through the website.  
           **Description**: User will be able to manually click on the report button. 
          **Scenario**: Once the user has their device out and website open, they can click on report. 

**3.2.3** The server shall use the user's coordinates to locate the user’s school to narrow down where the user is. 
          **Description**: User has to manually allow location to be grabbed from device. 
          **Scenario**: User is taken to "Find Me" and allows the website to take his/her location 

**3.2.4** User is directed to a list to clarify his/her school name. 
          **Description**: User manually chooses a school. 
          **Scenario**: Manually selected from a narrowed list of schools in their vacinity. 

**3.2.5** The website should display a list of scenarios to report. 
          **Description**: User must choose what event they want to report. 
          **Scenario**: For example if a school shooter is on campus, select "Shooting." 

**3.2.6** The website should display a list of buildings for the person to report shooter
          **Description**: Report where the SHOOTER is 
          **Scenario**: You are in the Library, but the shooter is in the USU report the USU. 

**3.2.6.1** The website should display a list of buildings for the person to report their own location
          Description: Report where YOU are
          Scenario: You are in the Library, but the shooter is in the USU report the Library.

**3.2.6.2** The website should display the exact location of the shooter on a map with respect to your own location.
          **Description**: The map will display red for the shooter and green where you are. 
          **Scenario**: You are in the Library, but the shooter is in the USU. The USU will show up in red and the Library 
          in green. 

       3.2.6.2.1 User should be able to repeat FR 3.2.4 and 3.2.5 if locations are updated. 
          **Description**: If either you or the shooter changes locations. 
          **Scenario**: You are in the Library, but the shooter is in the IT. 
      
**3.2.6.3** In both 3.2.6 and 3.2.6.1 Server must be updated. 
          **Description**: User pushes new report to the website. 
          **Scenario**: Server updates the SQL database, and pushes that information back to the display page. 


**3.2.7** The server shall send a text message to users with a link of the website and alerting them of a shooter. This 
          step requires a repeat of step 3.2.6 and 3.2.6.1 and 3.2.2
          **Description**: User who has not reported, or needs to update their report via new link can report their location.
          **Scenario**: You are in the Library, but the shooter is in the USU. The USU will show up in red and the Library 
          in green. 

**3.2.8** Users should be able to report other events like domestic abuse, grand theft auto (GTA), flooding, pipe leaks, etc in a similar fashion to that of the shootings report. 
     **3.2.8.1** Repeat 3.2.6.1 - 3.2.6.3 for this step 
 
**3.3 ** Administrators should manually pull the website up for usage. 
          **Description**: Users need to manually use their phones to type in and get on the website, desktop or mobile
            phone.
          **Scenario**: Student is in any place in the school, they hear a gun shot and they should be able to pull out
           their phone or their laptop and get into the website esns.life

**3.3.1** Admin will be able to click on the "Admin" button located on the homepage. 
**Description**: Administrator uses their device to click on "Admin" on the main page. 
**Scenario**: Administrator wants to view the whole map without it being cropped. 

**3.3.2** Admin should use their credentials to login to the admin webpage. 
**Description**: After the first login, system should automatically save their information for quicker login. 
**Scenario**: User enters username and password and they check their browser settings to save their password and username. 

**3.3.3** Admin has access to a full uncropped map of the campus to view all reports made
**Description**: After admin logs in this should be the first thing displayed. 
**Scenario**: Administrator wants to view the uncropped version of the map that is displayed to the student to view all reports made not just in respect to the user. 

**3.3.4** Admin can clear all previous reports in order to reset the server. After they reset server the server should accept new reports after. 
**Description**: Once the admin clicks on "Clear all reports" the map should no longer display any red or green on the map. 
**Scenario**: The event is over and no longer needs to display information. 

**3.3.5** Administrators can also guide themselves back to the home page
**Description**: Administrator wants to display the report page. 
**Scenario**: Administrator wants to make a new or updated report, or just view contact or about us page. 

**3.3.6** Admin can also disable/enable emergency mode. 
**Description**: Administrator wants to turn or emergency mode to view reports, or turn off reports so no more reports can be made.  
**Scenario**: Administrator wants emergency mode on the website, which removes the main picture so that it saves space and thus increases time. 

**3.3.7** There should also be a log out button for administrator page. 
**Description**: Administrator wants to log out so their admin control is not readily viewable. 
**Scenario**: Administrator wants to prevent other bystanders from seeing the full map. 
 

**3.2.10** Users (students and administration) alike should be able to contact the website managers in order to report problems with the website. This should be done via a contact box that will send an actual email to the websites gmail (esns.life@gmail.com) 
**Description**: Administrator wants to report an issue they previously had with the website. 
**Scenario**: Administrator couldn't click on report, and wants to report this issue for further inspection in case of other emergencies. 

**3.2.11** Users (students and administration)  should also be able to use an interactive map on the about us page to see school shootings since 2013.  
**Description**: User wants to know more about shootings in the US
**Scenario**: User can click on about us and see an interactive map with shootings that have happened in the US since 2013

## **3.3 Performance Requirements**
The most important requirement of our whole project is a nonfunctional requirement, the performance. Being a web application wi-fi or mobile data, our web application is carefully coded so that it may waste the least amount of space, thus in case of emergency allowing the fastest amount of packet transfers to the user. 

## **3.4 Additional Requirements**
The first requirements to be done are the functional requirements. However, these requirements should also be added over time to allow for a better performing website. 

**3.4.1** Administrators should be able to look up a particular student in case of shooting. This should only be allowed during or right after an emergency. 
**Description**:  Administrator wants to view student named "X" last name "Y" 
**Scenario**:  Administrator should be able to search the last reported whereabouts of "Y, X" 

**3.4.2** Families registered should also have access to see where their particular student is – only in case of an actual shooting taking place. Otherwise access will be denied. 
**Description**:  Family member wants to search student "Alabama, Arkansas" during an emergency.  
**Scenario**:  Shooting is taking place and Mom wants to know if Arkansas is okay, they should be able to search and located her daughter.

**3.4.3** Students not on campus will not be allowed to make any reports.   
**Description**:  Student not on campus will be allowed to directly view map, but not make any reports. 
**Scenario**:  Student is at home, and receives a notification. They should not be allowed to make any reports by disabling their report button. 

**3.4.4** Users will be allowed to ask for medical help.   
**Description**:  Student should be allowed to ask for medical help if they or someone else is injured as long as they know their location. 
**Scenario**:  Student is injured during the event and needs a paramedic. They or someone else should be able to request an ambulance. 






## **Website Purpose** 
### **Purpose 1.1**
The main purpose of this website is to be able to quickly locate shooter in case of a school emergency. The website will track the perpetrator by gathering information from students and administrator alike. The purpose of the map tracking the shooter is to cut down time needed to find the perpetrator. 

### **Purpose 1.2**
While the main purpose of the website is to be able to track shooter, it can also be used for other emergencies. The website also comes with a "Report Else" feature that allows you to anonymously report other incidents, like domestic abuse or an emergency that already happened. This feature works a little different than the "Report" button. 

## **Main Map**
The main map is shown on the first website, ESNS.life. This map is what allows other students to view where the shooter is. Red dots will be shown on the building(s) where reports are being made, where each dot represents a report done by a student. The more dots the more likely the shooter is in that building or surrounding areas. 

## **Anonymity**
Students will be anonymous 

## **Defining Users**
Students are considered those who are actively attending the school. This does not count in past students or students who are accepted, but not yet enrolled. Administrators are also allowed to see this information, and have more access than students do. Administrators count as any counting faculty member working at Fresno State.  

## **Reports**
Reports can be made by various ways. One way is for the student to directly report by clicking report button that will automatically send the information to be processed without being obvious to the perpetrator. This will send a report out to admin to look over and to notify the police. Once police are notified, other students and administrators will also be notified and the location of danger will also be shown to the student. Reports can also be made by the administrators, where the administrators follow a procedure similar to that of the student. Again, once police are notified students and administrators alike will be notified via text message and e-mail that there is a shooter present along with a link to the website. 
