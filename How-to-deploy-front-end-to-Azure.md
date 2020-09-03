Here you can find step-by-step guidance on how to deploy front-end to Microsoft Azure.

1. Step one - create account on Azure

You need an account so you can create, delete or manage resources in Azure.

* Basically you go to this [link](https://signup.azure.com/) and follow the next steps

2. Step two - create Azure App Service

So after you logged into the Azure you need to have a place where you will deploy your application. This place called Azure App Service and basically it creates a virtual machine to host your application and will be fully managed by Azure itself. Only thing you need to do is to create and define what framework you use and some extra stuff.

* Go to App Services (Can be located on the top bar and if not search for it)
* Press _Add_ button
* Next fill the Basics page as listed below: 

> Subscription -> Any available

> Resource Group -> BookCrossing-Lv514-Dev or Any available

> Name -> Any available

> Publish -> Code

> Runtime stack -> Node 12 LTS

> Operating System -> Linux

> Region -> UK South or Any available

> Linux Plan -> Any available 

> Sku and size -> Basic B2

* Press Review + Create
* Press Create

3. Step three - Configure deployment

Here we are going to choose how we want our application be deployed to App Service.

* Go to your new App Service
* Press the _Deployment Center_ button under Deployment
* Next choose _Local Git_ under Continuous Deployment (CI / CD)
* After choose _App Service build service_
* Press _Finish_

4. Step four - Deploy your application manually (Skip if you need [CI/CD pipeline](https://github.com/ita-social-projects/Bookcrossing-Front-End/wiki/How-to-configure-Travis-CI-pipeline-for-front-end) )

First we will start by getting credentials and Git Clone URL, you will need them to deploy your application. They can be found in Deployment Center -> Deployment Credentials.

* Clone front-end repository on your local machine using _**git clone https://github.com/ita-social-projects/Bookcrossing-Front-End.git**_ command
* Change the apiUrl to **new** back-end url inside /src/environments/environment.prod.ts file (Optional)
* Move to folder with cloned repository and run _**rm -rf .git**_ command
* Run _**git init**_ command
* Run _**git remote add origin { _Git Clone URL_ }**_ command
* Run _**git add --all**_ and _**git commit -m "any message"**_ commands
* Run _**git push origin master**_ command 
* Input username and password you got from Deployment Center

4. Step five - Change CORS policy (If you have [back-end deployed](https://github.com/ita-social-projects/Bookcrossing-Back-End/wiki/How-to-deploy-back-end-to-Azure))

So if you don't change this your front-end wouldn't be able to connect to back-end and vice versa.

* Go to your new App Service
* Press the _CORS_ button under API
* Check the _Enable Access-Control-Allow-Credentials_ box under Request Credentials
* And paste the back-end url into the empty field under Allowed Origins

6. Step six - Get yourself a treat
 
Good job well done.

If you followed every step that means now you have working front and back end deployed on Azure.
