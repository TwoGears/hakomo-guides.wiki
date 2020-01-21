# Setting up a server on win 2012 r2

# INSTALLATIONS

## Notes
* **Downloading**: You download on your computer and then copy/paste to server through remote desktop

## SQL Server
* before you download SQL Express you need to install 2 updates:
  * first this one: [KB2919422](https://www.microsoft.com/en-us/download/details.aspx?id=42153)
  * then this one: [KB2919355](https://www.microsoft.com/en-us/download/details.aspx?id=42334) > Download "Clear Compression Flag" and this exact update
    * Run "Clear Compression Flag" (nothing will happen visibly)
    * then run the update KB2919355

* Download on your computer SQL Express 2017 (2019 doesn't run on win 2012)
* Copy to server through remote desktop
* Run > Custom.
* On SQL Server Installation Center > "New SQL Server stand-alone installation.."
* "Feature Selection" section > remove: 
  * SQL Server Replication
  * Machine Learning
  * Full-Text
  * Add: Client Tools Connectivity
* "Database Engine Configuration" > Check "Mixed Mode"
  * Set Password
  * Click "Add Current User"

## SSMS
* Download and install SSMS - nothing special, you may need restart

## Web Installer Platform
* Download and install - nothing special

## IIS
* Open Server Manager > Top right "Manage" > "Add Roles and Features"
* On screen "Server Roles" make sure you check "Web Server (IIS)", the rest is default again. 

## Web Deploy
* Open Web Installer Platform > Search "Recommended" 
* Select "Recommended Server Configuration for Web Hosting Providers"
* Remove all PHP and Node if not needed

# SETTINGS

