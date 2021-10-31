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

* MainActivity pages has different toppings, quantity, username, email and submit order buttuons.

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot_1635705484.png)

* We can select the topings and quantity accordingly

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot_1635705523.png)

* When I click on summary button it redirects to OrderSummaryActivity and displays the order details.

![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot_1635707007.png)


* When clicked on order button it redirects to the email page to send the order details through email.


![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot_1635705530.png)


![](https://github.com/pravallika0697/Web-Programming/blob/main/Mobile/Mobile_ICP9/Documentation/Screenshot_1635706972.png)




