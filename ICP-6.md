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

**Code:**

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(101).png)

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(102).png)

**Output for Home page :** 

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(103).png)

**Routing Module:**

**Code:**

Using the Routing Module and router link the navigation is done between different pages.

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(104).png)

**Recipe Search page:**

HTML elements are looped over the list of data that is received as a response from the endpoint.

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(105).png)

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(106).png)

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(108).png)

Using the HttpClient service, I made a call using the client is and the secret to the endpoint, and the response is stored in a variable. This variable is bonded to HTML elements using ngFor, I have generated the list of recipes and places.

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(107).png)

**OUTPUT:**

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(112).png)

The user can navigate directly to the maps on click to view the distance.

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(110).png)

The user can navigate by clicking on the link to view the recipe.

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(113).png)

**Contact:**

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(115).png)

![](https://github.com/prakhya536/Web-Programming/blob/main/ICP6/documentation/Screenshot%20(116).png)






