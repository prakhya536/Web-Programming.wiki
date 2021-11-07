### ICP-10 
### ICP Group - 39
## Partner name: Pravallika Sai Krothapalli

***

### Developing earthquake information application for Android

**In ICP-10 we have learned the concepts like fetching JSON data from APIs, parsing the JSON data, handling errors, using the Async and usage of List View.**

## Objective : 

Earthquake Info App: Create a mobile application with the following requirements.
* The main activity should be a list of earthquakes with information.

* On clicking any item Earthquake, the user must be directed to the webpage of USGS which contains further information about the earthquake in the web browser.

* Follow all the three TODO instructions in the QueryUtils.java file and two more TODO instructions in the EarthquakeActivity.java file and AndroidManifest.xml to complete the functionality.


***

## Task

### TODO - 1

### Create a URL from the requestUrl string and make a GET request to it.

* The endpoint URL is stored in a string "requestUrl" and then creates an object for this URL to get it.

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Capture.PNG)

***

### TODO - 2
### Read from the Url Connection and store it as a string(jsonResponse)
* Open the URL connection.
* Reading the inputStream from the API using BufferedReader.
* Append the data to the StringBuilder by parsing the data.
* Close the connection

### TODO - 3
### Parse the jsonResponse string obtained in step 2 above into JSONObject to extract the values of

* Parse the JSON data.
* After extracting JSONObject we will get "mag","place","time","URL" Features Array.
* Extract the details by parsing them through the JSONObject.
* Add these details to the List.

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Capture1.PNG)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Capture2.PNG)



***


### TODO - 4
### Create a new intent to view the earthquake URI. Send the intent to launch a new activity.

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Capture3.PNG)



***

### TODO - 5 
### Adding internet permission to the application to get the data from remote API.

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Capture4.PNG)


***

### Layouts

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Capture5.PNG)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Capture6.PNG)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Capture7.PNG)

***

### Output

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Screenshot_1636314562.png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Screenshot_1636314570.png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Screenshot_1636314585.png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Screenshot_1636314628.png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Screenshot_1636314633.png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP10/Documentation/Screenshot_1636314617.png)

**The source code GitHub Repository: https://github.com/UMKC-APL-WebMobileProgramming/ICP10-pravallika0697/tree/main/Source/EarthquakeApp**

### THANK YOU 
**Prakhya S.**

**Pravallika K.**








