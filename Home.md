# **Seek Web Api**

The Seek Web Api was built in order to simplify the process of ads purchase from customers.

The solution contains the following projects.

* **Seek.Checkout.WebApi:** Contains the Web API engine
* **Seek.Checkout.WebApi.Tests**: Contains the basic Unit Tests for the WebApi modules.
* **Seek** : Contains the engine (core libraries) used by the Web API project
* **Seek.Migrations**: Contains the database migrations which allow the up and down of database versions.

### **The Web API**

In order to use the purchase WebApi, you can use the following resource.
* "seek/checkout" 

This resource is responsible for receiving the order model and returns the total price, based on pricing rules.
The expected order model contains the customer and the skus. 
The following example show a functional model (json):

```json
{
	"Customer": 
	{
		"Id": "unilever"
	},
  	"Skus": 
  	[
    	{ "Id": "classic" },
    	{ "Id": "classic" },
    	{ "Id": "classic" },
    	{ "Id": "premium" }
	]	
}
```
**Environment**

QA: http://seekcheckout.apphb.com/seek