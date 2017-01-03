##BackEnd Process:

###Model Class:

**Model Class** is nothing but **Persistent class(object)** it will automatically creating object in the database.

* User
* UserRole
* Product
* Category
* Supplier
* Cart
* Shipping Address
* Billing Address
* Card Payment 

##Data Access Object:
###Model Object: 
* This object is simple POJO containing get/set methods to store data retrieved using DAO class.

###DAO Interface:
* This interface defines the standard operations to be performed on a model object(s).
* In dao, get values from pojo classes(create ,edit ,delete opreations ara performed). 

###DAO Implementation:
* It implements above interface.This class is responsible to get data from a data source which can be database / xml or any other storage mechanism.