So, you wanna run Activator yourself? Well, let's get started then!

## Requirements

- OS: Windows 10 or above, macOS 10.15 or above, or Linux (Ubuntu 20.04 or above)
- Python 3.8 or above ([Install Python here](https://python.org))
- Git Installation ([Install Git here](https://git-scm.com/downloads))

## Installation

### Via GitHub

<img src="https://github.com/Prakhar896/ActivatorDocs/blob/main/wiki/img/gettingStartedForAdmins/githubReleases.png?raw=true" alt="Release Section on GitHub Picture" height="400px">

Download the latest stable release from the releases section by clicking on the `Source code (zip)` button.

Unzip the downloaded file and open the folder and save it to any location on the system.

> NOTE: The `.git` folder (aka Git services) will not be present when you download Activator from the releases section. If you want to use the Git services, you will have to clone the repository [via CLI](#via-cli) or manually hook up the remote.

### Via CLI

Open the terminal, change directory (`cd`) to the location you want to keep Activator and run the following command:

```bash
git clone https://github.com/Prakhar896/Activator.git
```

## Using the setup service

The Setup service (`setup.py` file) is a Python script that will allow you to interactively set-up Activator easily. We will not be running setup directly; we are going to run it through the [[Startup service]].



<img src="https://github.com/Prakhar896/ActivatorDocs/blob/main/wiki/img/gettingStartedForAdmins/startupMenu.png?raw=true" alt="Startup Menu Screenshot" width="450px">

> A screenshot of the startup menu that acts as a launchpad for all sub-systems and services.

Here are the steps:

1. Run the startup service by typing in the command `python startup.py` in the terminal. If the required dependencies (libraries) for Activator are not installed, the service will automatically trigger installation; please wait for it to finish. You should see the startup menu be displayed as shown above.
2. Run the setup service by typing in the option number `2`. The script will check for the presence of the `.env` file, which would indicate that the system has already been setup. In your case, the script won't find it and will trigger the setup procedures.
3. If you would like to re-install required dependencies, type `y` when prompted; else, type `n`.
4. In the second step of the setup procedures, the setup service will guide you through configuring how Activator functions. Read and respond to the prompts accordingly. Review the final configuration when you are done. The configuration will be saved in the `.env` file; if you want to change it, you can edit the `.env` file manually. You may refer to the configuration guide below for help if you need to.

### Configuration Guide

Environment Variables Guide:

    1) `RuntimePort` (Required) - The runtime port that the system will server HTTP content on.

    2) `APP_SECRET_KEY` (Required) - A secret app key that the system uses for file storage.

    3) `ActivatorAPIKey` (Required) - An API key that will be used by the API service to authorised client requests and by JS files to connect to the system.

    4) `EmailingServicesEnabled` (Optional Service Add-on) - When set to 'True', the system is granted permission to use its emailing services and send emails of various types to users.
        If set to 'True', the following other variables are required for emailing services:
            1. `ActivatorSystemEmail` - The @gmail.com email address given for the system to use to send out emails.
            2. `ActivatorSystemEmailAppPassword` - The App Password for the Google Account associated with the email address.
    
    5) `GeolocationEnabled` (Optional Service Add-on) - When set to 'True', the system is granted permission to use IP geolocation services to store geo data and display said data to users.

    6) `FireRTDBEnabled` (Optional Service Add-on) - When set to 'True', the system connects to Firebase Realtime Database and stores data in it as a cloud database.
        If set to 'True', a serviceAccountKey.json file must be at the root of the system folder.
        Also, the following variable must be present as well:
            1. `RTDB_URL` - The URL for the Firebase Realtime Database
    
    7) `MSAuthEnabled` (Optional Service Add-on) - When set to 'True', the system's multi-factor authentication (MFA) services are enabled and users can add a MFA security layer to their accounts.
        If set to 'True', the following other variable must also be present:
            1. `RapidAPIKey` - The API key associated with your Rapid API account so the system can connect to the Microsoft Authenticator API.

    8) `RegistryAccessOpened` (Optional Service Add-on) - When set to 'True', Open-Access Product Registry services are enabled and authorised client requests to update the registry will be accepted.
        If set to 'True', the following other variable must also be set:
            1. `AdminKey` - Used by client requests to authenticate themselves and could also be used by admins to access admin endpoints of the system.

## Booting

After you are done with the setup service, Activator is ready for boot! You can boot the system by running the startup service (`python startup.py`) and selecting the boot option (`1`).

![Activator Booting](https://github.com/Prakhar896/ActivatorDocs/blob/main/wiki/img/gettingStartedForAdmins/booting.png?raw=true)

> A screenshot of Activator booting. You should see all of the service add-ons initialize, if you enabled any, and the system booting and serving HTTP content.