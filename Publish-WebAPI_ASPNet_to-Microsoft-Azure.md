Welcome to the Publish WebAPI_ASPNet_to Microsoft Azure wiki!

# WebAPI_ASPNet

**Author**: DUC CUONG BUI  
**Project:** School manage aspnetcore  
**GitHub Repository URL**: (https://github.com/bdcuongvn83/working_time_manage.git))  
**License**: MIT License  

# **Demo and guide to publish WebAPI to Azure:**

![image](https://github.com/user-attachments/assets/4f7c0812-ca71-4d63-9250-673cb1305fa8)



# The features of this software include:  
### Functions: 
► Managing resource such as table Student by handling HTTP Request(Post, GET, PUT, DELETE)

# Techniques used in this project:  

✔ Create Azure SQL Database  
✔ Implementing WebAPI built using ASP.net EF core.   
✔ Handling HTTP Request(Post, GET, PUT, DELETE)  
✔ Publish WebAPI to App service, and Azure API management  


# ERD structure:  

1 basic table : student 

# Source code structure:  

![image](https://github.com/user-attachments/assets/a7a3f729-8686-4874-bef3-b6d7146876f1)


## Getting started  


► **1. Create SQL Database on Microsoft Azure;**
Go to Azure Portal → SQL Databases → Create SQL Database

![image](https://github.com/user-attachments/assets/4d4f5469-0020-47b9-9a48-973f72fc4eca)

* 1. Search for SQL Database → Click Create
* 2. Fill in the details:
Database Name: Example: university_db.
Server: Click Create new → Fill in:
Server name: Example: universityserver
Location: Choose a region close to your users.
Authentication: Use SQL Authentication.
Admin Login: Example: adminuser
Password: you choose a secure password.

* 3. Click Review + Create → Click Create.

► **2. copy connection string from Azure SQL Database, edit file**  
![image](https://github.com/user-attachments/assets/d96d335f-63de-4b2c-a6f0-1cb2723057c2)  

![image](https://github.com/user-attachments/assets/63f8fef6-07d8-4ac9-b08c-8b1d48f7c342)  

**2.B Edit source to use Swagger on production environment**  
![image](https://github.com/user-attachments/assets/18f75091-9e30-4b10-b626-1dbd999c20a0)

► **3. Create table Student and insert some data to Azure SQL Database.**  
2 options : do Manually or Package Manager Console (PMC)  

![image](https://github.com/user-attachments/assets/8e835cc3-04e5-49c5-8885-1dc09158ba00)

Run the following commands in Package Manager Console (PMC) in Visual Studio:  
`Add-Migration InitialCreate`
`Update-Database`

► **4. Publish Project WebAPI on your Visual Studio**

![image](https://github.com/user-attachments/assets/8795299a-19fc-4306-b8a7-7f94155b8177)

**Create AppSerice** :  
Create resource and create new hosting (select free)  
![image](https://github.com/user-attachments/assets/8e3cd767-900b-4750-aa97-ee75b099d597)

Clict Create button.  

![image](https://github.com/user-attachments/assets/0ad59625-7a74-44a4-825b-6471cebe8cac)

**Create API Management** :  
![image](https://github.com/user-attachments/assets/f6be4b54-7a4b-42ca-b70f-f32d10121484)

Create resource group for WebAPI and API manage service

![image](https://github.com/user-attachments/assets/965e31dd-50c2-4f7a-b6ca-cd2ccb68b95e)

create API success:
![image](https://github.com/user-attachments/assets/a32c0cc5-0402-4d31-bf5b-967c67290535)

Publish  (you can select using Github if needed)
![image](https://github.com/user-attachments/assets/ebefe43c-c0d5-4a66-8429-1cdf6230d39d)

► **5 Link API manament on Azure**  

Go to Azure -> App Service -> select WebAPI that create in step 4 above.  
**Do link API management**  

![image](https://github.com/user-attachments/assets/27ee6459-7e49-4061-b93a-cb6cf7371853)

► **6 Publish again, for all of APIs mapping API manament on Azur**e  
Connect API success on Azure:  
![image](https://github.com/user-attachments/assets/8ba49e1a-dac6-412a-91c1-58e842a47144)


► **7. open browser, connect Swagger page:**

Run success:  

https://webapiportal20250201095001.azurewebsites.net/swagger/index.html  
![image](https://github.com/user-attachments/assets/3e86d263-1721-4a54-8995-21e8279d1561)


► **8. Using Postman to test connect API**:

![image](https://github.com/user-attachments/assets/7d6e1ba5-b31d-414d-9464-3000c8e3e017)


**Tutorial:**  


**Thank you for reviewing the guide! If you have any questions or need clarification, feel free to ask. Your feedback is always welcome to help improve the material.**
