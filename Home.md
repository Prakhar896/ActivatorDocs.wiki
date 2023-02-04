<img src="https://github.com/Prakhar896/ActivatorDocs/blob/main/activatorLogo.png?raw=true" alt="Activator Logo" width="350px">

# Activator

Activator is a product activation service that not only efficiently activates copies of several products but also provides users a unique dashboard experience to manage all of their copies in one place. It prevents the hassle of managing different copies of different products with different versions and provides a single access point to manage all of them, even if you are not on the computer where they are installed.

## The Dashboard

![Dashboard Home Screenshot](https://github.com/Prakhar896/ActivatorDocs/blob/main/wiki/img/dashboardHome.png?raw=true)

> A screenshot of the dashboard of an Activator account with one copy of a product activated.

The dashboard is the main interface of Activator. It offers a unique and responsive experience to see all of your copies and their details in one place. 

You can see details of your copies, remotely de-activate your copies, remove blank products from your account, and much much more!

## How Activation Works

![Activation Text](https://github.com/Prakhar896/ActivatorDocs/blob/main/wiki/img/activationText.png?raw=true)
> A screenshot of the activation notice text that appears when you initially run any product that uses Activator.

Whenever you run any copy of a product that conforms to Activator's Digital Rights Management (DRM) and License Management process, it will check if the copy is activated. If it is not, it will show a notice that will guide you through the activation process.

Here's how it works step-by-step.


**Activation Process:**
1. The copy will check if a `licensekey.txt` file is present in the copy folder. If not, it will trigger the activation script.
2. The copy will locate the latest online Activator server.
3. The copy will display some activation information text to let you know what is happening. (The text is shown above)
4. After typing in your preferred username, the copy generates two identifiers for your computer:
    1. Based on hardware identifiers such as serial number and other IDs, a new and unique-to-your-computer identifier called Hardware Serial Number (HSN) is generated.
    2. Based on the time and HSN, a new and unique-to-the-copy identifier called Copy Serial Number (CSN) is generated.
5. The copy submits these identifiers and requests for copy activation; the Activator server then gives it a unique license key that will be stored in a `licensekey.txt` file at the root of the copy folder.
6. Program execution continues as normal.

> NOTE: None of your private information is divulged online during the activation process. All identifier generation is carried out on your computer only.


**Using your Activator account:**
1. If you did not already have an Activator account, one would have been automatically created for you when you activated your first copy. Each account is uniquely separated and based on your HSN.
2. To log in to your Activator account, go to the `licensekey.txt` file in any of your activated copies' folder. It will contains a link to login to your Activator account.
3. Then, you can manage your copies and account from the dashboard.


A more detailed user guide has been written in the [[Service Guide for Users]] page in this wiki.

Copyright © 2022-2023 Prakhar Trivedi