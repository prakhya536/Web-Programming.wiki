**Introduction:**

This ICP is based on Angular Routing and Restful APIs.

**API Endpoint:**

I have created applications on Four Square and EDAMAM API for place and recipe data.

Steps to create an Application:

Create an Account using https://foursquare.com/

Login to the Account and create an application for the place search.

Refer to https://developer.foursquare.com/docs/api/venues/search documentation and pass the query parameters as required.

Use the client id and client secret for the API request that you make.

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(97).png)

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(98).png)

Create an Account using https://developer.edamam.com/

Login to the Account and create an application for the Recipe search.

Refer to https://developer.edamam.com/admin/applications documentation and pass the query parameters as required.

Use the App id and Application Keys for the API request that you make.

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(99).png)

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(100).png)

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(101).png)

TASK: Create a Recipe and restaurant Search application

I have implemented routing in this task and created 3 menu options and the page gets routed based on the selection.

Angular provides the Routing module which is very efficient.

Using the HttpClient, I have mage get request call to get the data based on the user request.

The user can use the text-boxes to search the recipe and restaurant, these inputs are passed as query parameters to fetch the data.

The user can also subscribe to the newsletter from the home page.

Code:

