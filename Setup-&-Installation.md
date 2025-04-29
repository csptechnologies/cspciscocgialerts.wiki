# CSP Fake Informacast
CSP Fake Informacast is an open source tool that replicate's SingleWire Informacast for telephony enthusiasts. With this tool, you will be able to send Alerts to supported cisco Devices, via a web UI. Examples are Below
![image](https://github.com/user-attachments/assets/2f415e54-753c-40c4-9a9a-9f203b82e833)
![image](https://github.com/user-attachments/assets/7ae52c6a-3c1c-48d6-870b-303ab7696960)
![image](https://github.com/user-attachments/assets/4c543316-0e50-4463-b4da-cfa10bee1c58)

***

## Prerequisites
Python version 3
Must know the IP of your cisco phones
Must have the Web UI Enabled on your cisco phone
Must have authentication setup for cisco phones (if you are using a custom config file, on the authenthicationURL parameter, you can use http://api.csptech.org/cisco.php)

***
## Windows
1. Clone the Repository ``git clone https://github.com/csptechnologies/cspfakeinformacast``
2. Run this command to install the required python modules ``pip install flask requests flask_httpauth``
3. Open the App.py file in a code editor or a text editor and modify the Phone's IP Field and phone password field
4. Open up the same directory on command prompt (can do by right clicking) and run ``python App.py``
5. You should now be able to visit the webpage running on ``http://localhost:4570``
Default username and password is ``admin``

## Linux
1. Clone the Repository ``git clone https://github.com/csptechnologies/cspfakeinformacast``
2. Run this command to install the required python modules ``pip3 install flask requests flask_httpauth``
3. Open the App.py file in a code editor or a text editor and modify the Phone's IP Field and phone password field
4. Open up the same directory on command prompt (can do by right clicking) and run ``python3 App.py``
5. You should now be able to visit the webpage running on ``http://localhost:4570``
Default username and password is ``admin``