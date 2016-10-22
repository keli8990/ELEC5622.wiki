**Welcome to the E-Health Monitor by WebRTC wiki!**

-----
# Context
* [Concept of project](#title1)
* [Requirements](#title2)
* [Features](#title3)
* [Technical Overview](#title4)
* [Team members list and contribution](#title5)
* [Conclusion of project](#title6)

-----

<h1 name="title1">Concept of project</h1>
User data shall be classified according to the username and password, so that each user is able to log in on the system and view their personal health data. Each user has different types of health information. All these raw health data are measured by E-Health devices, like Glucometer Sensor, Patient Position Sensor (Accelerometer), Electrocardiogram Sensor (ECG) and Electromyography Sensor (EMG). According to the usage of data, it will be analysed separately. For each type of data, the system already has a normal range. If the user’s personal data exceed/below the range, the system will send an alert to the user. Thus, user’s body features can be monitored.<br><br>
Besides, the user can subscribe more than one doctor from the website. In other words, users are able to send their health information (like ECG, EMG parameter) and a short video to describe their symptoms to doctor visually. Also, the patients’ clinical history will be saved as digital format, doctors will take both the health parameters and the video content into account to present a relative accurate diagnosis.<br><br>
The recording function provided by WebRTC, this allows doctors is able to view patients’ status remotely. WebRTC doesn’t need any specific requirement and installation. Moreover, the code for recording, which responses for maintaining call histories between each patient and doctor. Thus, hospital communications can be built and integrated with the healthcare WebRTC project.

**Key workds:** 
`e-Health kit` `WebRTC` `Biological signal` `Remote diagnostics`

<h1 name="title2">Requirements</h1>
To meet the user’s demand, the system needs to have two different access to entering in, one for the doctor, the other for ordinary users. Users who log in as different identities can enter in different main interfaces to get different functions.<br ><br >
 For doctors:
* Enter the login system according to the username, password and doctor identity.
* View information for all users who the doctor are responsible for, including personal basic information, symptoms description and health data records.
* A small talk session can be built to communicate with users.
* Check out appointments schedule in the personal calendar.

<br>
 For ordinary users:
* Enter the login system according to the username, password and user identity.
* Personal health data, heart rate and skin conductivity data from galvanic skin response sensor, can be recorded and stored in the database.
* View personal basic information and health parameters, highlight the abnormal parameters.
* Some recommendations and news for personal health and related health data.
* Update own information and data.
* Have a small talk with the doctor.


<h1 name="title3">Features</h1>
<br >
The client end
* get e-health data from Arduino services' sensers
* transfer the data into the database in the format of Restful

The server end
* handle the request from the client end and store the e-health data into the database
* provide the front end webpage for 2 roles to log in  where the patient is logged as user and doctor is logged as doc
* doc will be able to see all the information of the user
* users are able to update their profile
* the server end provides a one-to-to video call between doc and user
* if the e-Health data is beyond one set range, the data will turn into red whereas it will turn into green.
* every single attribute from one user can be shown as a line chart over time and is able to be exported as a format of excel.
* provide an appointment service for users for the following medical diagnoses and doc can see this appointment from his calendar.
* provide a lifestyle news page for the users to get the related health news.
* provide a message box for users and docs to communicate.



<h1 name="title4">Technical Overview</h1>
There are two main technologies used in the project, one of them is the e-Health Sensor Platform with Arduino Shield, another is the Web RTC.
### Arduino e-Health Kit
The e-Health Sensor Shield allows Arduino users to perform biometric and medical applications where body monitoring is needed by using 5 different sensors. This information can be used to monitor in real time the state of a patient or to get sensitive data in order to be subsequently analysed for medical diagnosis. Biometric information gathered can be wirelessly sent using any of the 6 connectivity options available: Wi-Fi, 3G, GPRS, Bluetooth, 802.15.4 and ZigBee depending on the application. With those sensor, we are able to acquire biological signal, such as ECG. Electrocardiogram Sensor (ECG) has grown to be one of the most commonly used medical tests in modern medicine. Its utility in the diagnosis of a myriad of cardiac pathologies ranging from myocardial ischemia and infarction to syncope and palpitations has been invaluable to clinicians for decades. The accuracy of the ECG depends on the condition being tested. A heart problem may not always show up on the ECG. Some heart conditions never produce any specific ECG changes. ECG leads are attached to the body while the patient lies flat on a bed or table.
### Web RTC
WebRTC (Web Real-Time Communication) is a collection of communications protocols and application programming interfaces that enable real-time communication over peer-to-peer connections. This allows web browsers to not only request resources from backend servers, but also real-time information from browsers of other users. In this project, we use the Web-RTC to ensure the communication and diagnosis between doctors and patients. 

<br>
Major components of WebRTC include:
* `getUserMedia`, which allows a web browser to access the camera and microphone and to capture media.
* `RTCPeerConnection`, which sets up audio/video calls.
* `RTCDataChannel`, which allow browsers to share data via peer-to-peer.

<br>
The WebRTC API also includes a statistics function:
* `getStats`, which allows the web application to retrieve a set of statistics about WebRTC sessions. 

<h1 name="title5">Team members list and contribution</h1>
Please from the link for [detailed information](https://github.com/keli8990/ELEC5622/wiki/Team).

<h1 name="title6">Conclusion of project</h1>
The project basically fulfills all requirements by utilizig the knowledge learnt in the ELEC5622. It designs WebRTC, although still being only some basic functions, could already satisfy patients and doctors' needs, and it provides an effective method of remote diagnosis for doctors. Furthermore, the e-Health data collected by Arduino shield would display on website by graphics processing, which could help patients to get a better picture of their health condition.
Performance and stability of the whole system has been tested and some problems occurred in the development process have also been addressed.<br><br>

Although the project implements the basic ideas, further research is still needed regarding its application. It only can test two types of biomedical signals,such as HR, SC. We hope that if there are more biomedical signals could be tested through the project in the future. It would be widely used in our lives.