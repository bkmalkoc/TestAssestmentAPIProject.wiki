Welcome to Rest API project!

This project has created on visual studio using C# and followed MVC path.

The challenge is:

The API should 2 have endpoints. One endpoint should take an array of orders and return a JSON structure containing the prices for each order item and the total for the order. The second endpoint should take an array of orders and return a JSON structure containing the distribution totals for each order. It is up to you to define an appropriate JSON structure for the order prices and an appropriate JSON structure for the distributions.

JSON values has mocked into the code. Endpoints make request to the mocked code.

First endpoint: 
http://localhost:62751/api/values/{orderNumber}

Example:
http://localhost:62751/api/values/20150118000001

Second Endpoint:
http://localhost:62751/api/values/getList?ordersArray={orderNumber}&ordersArray={orderNumber}

Example:
http://localhost:62751/api/values/getList?ordersArray=20150118000001&ordersArray=20150117000001