#Step 1: -----------------------
#If you have not already done so, as an administrator, in a PowerShell command line, run the following cmdlet

Import-Module SitecoreInstallFramework

#Step 2: -----------------------
#To install the Solr cores, run the following cmdlets with the required parameters for your server roles:

Install-SitecoreConfiguration –Path "C:\SitecoreInstaller\XP1 Configuration files 9.0.2 rev. 180604\xconnect-solr.json"

Install-SitecoreConfiguration –Path "C:\SitecoreInstaller\XP1 Configuration files 9.0.2 rev. 180604\sitecore-solr.json"

#Step 3: -----------------------
#To install the server roles, run the following cmdlets with the required parameters for your server roles:

#For CM installation
Install-SitecoreConfiguration –Path "C:\SitecoreInstaller\XP1 Configuration files 9.0.2 rev. 180604\sitecore-XP1-cm.json"

#For CD installation
Install-SitecoreConfiguration –Path "C:\SitecoreInstaller\XP1 Configuration files 9.0.2 rev. 180604\sitecore-XP1-cd.json"

#For Processing Service
Install-SitecoreConfiguration –Path "C:\SitecoreInstaller\XP1 Configuration files 9.0.2 rev. 180604\sitecore-XP1-prc.json"

#For Reporting Service
Install-SitecoreConfiguration –Path "C:\SitecoreInstaller\XP1 Configuration files 9.0.2 rev. 180604\sitecore-XP1-rep.json"

# For Collection setup
Install-SitecoreConfiguration –Path "C:\SitecoreInstaller\XP1 Configuration files 9.0.2 rev. 180604\xconnect-xp1-collection.json"

# For Collection Search Setup
Install-SitecoreConfiguration –Path "C:\SitecoreInstaller\XP1 Configuration files 9.0.2 rev. 180604\xconnect-xp1-collectionsearch.json"

# For Marketting Automation Reporting
Install-SitecoreConfiguration –Path "C:\SitecoreInstaller\XP1 Configuration files 9.0.2 rev. 180604\xconnect-xp1-MarketingAutomationReporting.json"

# For Marketting Automation
Install-SitecoreConfiguration –Path "C:\SitecoreInstaller\XP1 Configuration files 9.0.2 rev. 180604\xconnect-xp1-MarketingAutomation.json"

#For Reference Data service
Install-SitecoreConfiguration –Path "C:\SitecoreInstaller\XP1 Configuration files 9.0.2 rev. 180604\xconnect-xp1-ReferenceData.json"