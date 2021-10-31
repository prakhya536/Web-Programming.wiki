### ICP 9: Developing an application using Android Studio

### Group No: 39
***

**Name: Prakhya Srungarapu**

**GitHub Repository:https://github.com/UMKC-APL-WebMobileProgramming/ICP9-prakhya536**


***

**My partner details**

**Name: Pravallika Sai Krothapalli**


**GitHub Repository: https://github.com/UMKC-APL-WebMobileProgramming/ICP9-pravallika0697**



***



**Source code**

https://github.com/pravallika0697/Web-Programming/tree/main/Mobile/Mobile_ICP9/Source/PizzaOrderingApp


***

### Task 1
* Create a mobile application(PizzaOrderingApp)
* Create an order page with checked boxes
* After submitting an order, it will auto-navigate the user to the order summary page.
* User can send an email with the summary of the order details.


***


### MainActivity

The manifest includes both the MainActivity and the primary activities, allowing intentions to travel between them and data to be transmitted. The button summary calls the function submitOrder. Using an explicit purpose in the function, you may shift to the summary activity and transfer data from the input form and the getOrderSummaryMessage method to the summary page.

SummaryOrderActivity and calculatePrice are critical routines for processing user inputs and computing the price of the pizza depending on which topping options have their checks marked. To change the original code (for coffee ordering) to a pizza ordering app and add more topping options, modifications were made to these functions and other parts of the application.

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(182).png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(183).png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(184).png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(185).png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(186).png)

### SummaryOrderActivity

The sendEmail function is called when you click the submit button on the main activity. Send email generates a string from certain input data, such as name, email, and the summary provided previously, which may be processed into the email's address, subject, and body. This string is used with the implicit objective of exiting the main activity, launching any email client, and sending an email using the shared data for the address, subject, and body.

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(187).png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(188).png)


***

### Output

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Capture.PNG)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Capture1.PNG)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Capture2.PNG)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Capture3.PNG)






***



**Source code**

https://github.com/pravallika0697/Web-Programming/tree/main/Mobile/Mobile_ICP9/Source/PizzaOrderingApp


***

### Task 1
* Create a mobile application(PizzaOrderingApp)
* Create an order page with checked boxes
* After submitting an order, it will auto-navigate the user to the order summary page.
* User can send an email with the summary of the order details.


***


### MainActivity

The manifest includes both the MainActivity and OrderSummaryActivity, the MainActivity page contains toppings checkboxes, username, email, quantity, sendEmail and SubmitOrder activities. When we click on summary it redirects to the OrderSummaryActivity page and displays the summary of the order details. It also has the function BackToOrder function which redirects back to MainActivity page.

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(189).png)

The sendEmail function is called when you click the submit button on the main activity. Send email generates a string from certain input data, such as name, email, and the summary provided previously, which may be processed into the email's address, subject, and body. This string is used with the implicit objective of exiting the main activity, launching any email client, and sending an email using the shared data for the address, subject, and body.

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(190).png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(192).png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(193).png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(194).png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(195).png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(196).png)

### SummaryOrderActivity

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(197).png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot%20(198).png)


***

### Output

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot_1635705484.png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot_1635705523.png)

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot_1635707007.png)


![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot_1635705530.png)


![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot_1635706972.png)




