<h1 align="center"> 
Software Requirements Specification <br>
for <br>
Book Store Management System (BSMS) 
</h1>

<div align="right">  

[![Download SRS](https://custom-icon-badges.demolab.com/badge/-Download-blue?style=for-the-badge&logo=download&logoColor=white "Download SRS")](https://github.com/haiderCho/CSE327-Project-BSMS/blob/main/Documents/SRS.pdf)

</div>

# Chapter 1
## 1. Introduction

  ### 1.1 Purpose
   * The Book Store Management System (BSMS) web application is intended to provide complete solutions for vendors as well as customers through a single  gateway using the internet as the sole medium. It will enable vendors to setup online shops (in this case Books), customer to browse through the shop and purchase them online without having to visit the shop physically. The administration module will enable a system administrator to approve and reject requests for new orders and maintain various lists of book category.
   * This document is meant to discuss the features of BSMS, so as to serve as a guide to the developers on one hand and a software validation document  for the prospective client on the other.

  ### 1.2 Intended Audience
   The intended readers of this document are:
   - Developers.
   - Project Testers.
   - Marketing Department.
   - Website Owners, managers and coordinators.

  ### 1.3 Intended Use

  * **Developers:** <br>
      Developers can use this SRS to easily understand what’s the project about, which part they should focus more, which part to improve, find if there is any scope to add new features or function for any upgrade.

  * **Project Testers:** <br>
      Testers can use this SRS to test the software as per requirements. This will make the testing more organized as from SRS testers can easily get the idea where to look and what error or bug they should be looking for.

  * **Marketing Department:** <br>
      Marketing department can use this SRS to get an idea about what the features are of this project, how these features will help the clients or users and what/how they are going to promote it to prospective clients.

  * **Website Owners, managers and coordinators:** <br>
      This document will provide them with enough info about the project on how to thoroughly utilize the full functionality of the project.

  ### 1.4 Product Scope
   * The document only covers the requirements specifications for the BSMS.
   * This document does not provide any references to the other component of the BSMS. 
   * All the external interfaces and the dependencies are also identified in this document.
   * The overall scope of the feasibility study is to provide sufficient information to allow a decision to be made as to whether the project should proceed and if so, its relative priority in the context of other such existing Technology.
   * The Functional & Non-Functional scope will be discussed in Section/Chapter 3.

  ### 1.5 Risk Definition
  * For unstable network connection, conversation between host and client can be disrupted.
  * Too many server request is not controllable for the server.

   # Chapter 2
   ## Overall Description
   BSMS is aimed towards the vendors who want to reach out to the maximum cross-section of customer and common people who can be potential customer. This project envisages bridging the gap between the seller and the customer. BSMS should be user-friendly, quick to learn and reliable software for the above purpose. BSMS is intended to be a stand-alone product and should not have many dependencies. It should run on both UNIX and Windows based platform.

  ### 2.1 User Classes and Characteristics
  **User: Administrator**
   - Functions: The Administrator is the super user and has complete control over all the activities that can be performed. The application notifies the administrator of all shop creation requests, and the administrator can then approve or reject them. 
   - Database Management: Control the database and keep track of all records of customers and product details. The administrator also manages the list of available product categories. The administrator can also view and delete entries in the user database.
   - Managing Sales to Customers: Responsible for properly allocating the selected product according to the customer9s choice and delivering product to the customer. 
   - View Product Stocks: Keep track of each product item9s stocks for selling purpose.

  **User: Customer**
   * Functions:
   * Login: Customers must have a valid login id to enter into the site.  
   * View and edit Own Details: Can view/edit their personal profile information (such as phone number and shipping address).
   * Choosing and comparing products: Can view all available products and can compare them and make a choice for purchasing products. 
   * Purchasing: A Customer can browse through the shops and choose products to place in a virtual shopping cart. The shopping cart details can be viewed and items can be removed from the cart.
   * Giving Feedback to Customer Care: Can give feedback to the 24X7 Customer Care Service center about their impression for the site and services. 
   * Logout: Customer must logout of the site after purchasing products.

  **User: Visitors**
 * Visiting the Site: Can only visit the site without registration. 
 * Registration: New users can sign up by creating new ID.

  ### 2.2 User Needs

  ### 2.3 Operating Environment
   * Any kind of OS that supports internet browsing.
   * Any famous browsers, for a model we are taking Chromium:116.0.5845.96 based browsers.

  ### 2.4 Constraints
  * The project must be finished within 2-3 months.
  * Limited Database, Class diagram and its implementation.
  * There is no maintainability of back up so availability will get affected. 
  * Limited to HTTP/HTTPS. 
  * Real-life credit card validation and Banking system is not implemented. 
  * No multilingual support.

  ### 2.5 Assumptions
   * Users can read and write English.
   * Users have devices that support internet service.
   * Users have internet connection .
   * Users are familiar with web browsing and can interact with website.
   * Users are familiar with  the  Shopping related  terminology  like  Shopping cart/Checking out/Transaction etc. 

  # Chapter 3
  ## Requirements
    
  ### 3.1 Functional Requirements [Initial]: 
   * Secure registration and profile management facilities for Customers 
   * Browsing through the e-store to see the items that are there in each category of products like books (Biographies , History, Fiction etc.). 
   * Adequate searching mechanisms for easy and quick access to particular products and services.
   * Creating a Shopping cart so that customers can shop "n" no. of items and checkout finally with the entire shopping carts. Customers can add or delete items in the cart. 
   * Regular updates to registered customers of the BSMS about new arrivals. 
   * Strategic data and graphs for Administrators and Shop owners about the items that are popular in each category and age group. 
   * Maintaining database of customers and inventories. 
   * Shop employees are responsible for internal affairs like processing orders, assure home delivery, getting customer's delivery-time feedback, updating order's status and answering client's queries online. 
   * Feedback mechanism, so that customers can give feedback for the product or service which they have purchased. Also facility rating of individual products by relevant customers. 
   * Adequate payment mechanism and gateway for all popular credit cards, cheques and other relevant payment options, as available from time to time. 

  ### 3.2 Non Functional Requirements [Initial]: 
   * Secure access of confidential data (user details). 
   * 24 X 7 availability.
   * Better component design to get better performance at peak time.
   * Product placement space where it will effectively catch the customer's attention. 
   * In addition to the above mentioned points, the following are planned to be delivered if deemed necessary: 
   * Warehousing within the very ambits of the project 
   * More payment gateways. 
   * Dynamic price model by which prices can be changed based on demand and supply.  

  ### 3.3 Safety Requirements 
 * System use shall not cause any harm to human users.  

  ### 3.4 Security Requirements 
 * System will use secured database 
 * Normal users can just read information but they cannot edit or modify anything except their personal and some other information. 
 * System will have different types of users and every user has access constraints.  

  ### 3.5 Error handling  
  BSMS shall handle expected and non expected errors in ways that prevent loss in information and long downtime period

  NB: This list is by no means, a final one. The final list will be dictated by implementation & time constraints.

  # Appendix
  ## Glossary

  ### SRS
  A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.

   ### OS
  An operating system (OS) is system software that manages computer hardware and software resources, and provides common services for computer programs.

   ### 24x7
   24x7 means "24 hours a day, 7 days a week" and is used to describe a service, such as computer server monitoring.

***

  # Revision History
  
  ### Prepared by:
  [Nafiz Haider Chowdhury](https://github.com/haiderCho) - 1721587642. <br>

  North South University. <br>
  Software Engineering (CSE327). <br>
 
  <br>

  | Revision |     Date    |                 Author(s)              |  Description  |
  | :------: | :---------: | :------------------------------------: | :-----------: |
  |     1    |  22.08.2023 |   [NHC](https://github.com/haiderCho)  |               |