* download SQL Server & Management studio on your computer
* Login in remote desktop
* copy those files and paste to desktop of server

# NOTES
* **Downloading**: You download on your computer and then copy/paste to server. 

## SQL SERVER
* before you download SQL Express you need a specific update for win 2012: [KB2919355](https://www.microsoft.com/en-us/download/details.aspx?id=42334) > Download "Clear Compression Flag" and this exact update
* Run "Clear Compression Flag" (nothing will happen visibly)
* Run the update

* Download on your computer SQL Express 2017 (2019 doesn't run on win 2012)
* Copy to server through remote desktop
* Run > Custom.
* On SQL Server Installation Center > "New SQL Server stand-alone installation.."

## IIS
* Open Server Manager > Top right "Manage" > "Add Roles and Features"
* On screen "Server Roles" make sure you check "Web Server (IIS)", the rest is default again. 