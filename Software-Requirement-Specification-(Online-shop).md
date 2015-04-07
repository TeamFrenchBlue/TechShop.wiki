<div align="center">

<h1> Software Requirement Specification <h1>
<h2>April 7, 2015<br/>
 Web shopping system<br/>
 Ivan Yonkov</h2></div>

### 1.0. Introduction ###
_**1.1. Purpose**_  
The purpose of this document is to present a detailed description the Web shopping system (hereinafter called **Online shop, Tech Shop** or simply **Shop**). It will explain the purpose and features of the system, the interfaces of the system, what the system will do, the constraints under which it must operate and how the system will react to external stimuli. 
  
_**1.2. Scope of the project**_   
This project will be simultaneously an Online shopping system for the customer endpoint and an CMS for a local editor (hereinafter called **editor, administrator** or simply **admin**). This system is designed for ease of use of the customer in order to find its desired object by most wanted criteria with the help of marketing purposes such as promoting certain items or all of them because of a local holiday or another event, such as Black Friday.  
For the editor's point of view, it's designed to easily manage the availabilities and quantities, adding/editing items or promoting them.  

_**1.3. Overview of Document**_   
The next chapter, the **Overall Description** section, of this document gives an overview of the functionality of the product. It describes the informal requirements and is used to establish a context for the technical requirements specification in the next chapter.  
The third chapter, **Requirements Specification** section, of this document is written primarily for the developers and describes in technical terms the details of the functionality of the product.  
Both sections of the document describe the same software product in its entirety, but are intended for different audiences and thus use different language.   
### 2.0. Overall description ###
_**2.1. System Environment**_  
![System Environment](http://i.imgur.com/pFBdsh1.png)   
<p align="center"><b>Figure 1 - System Environment</b></p>

The online shopping system has two active actors and one cooperating system. Both of them are accessing their parts from the internet. The **Customer** has an access to the online shop. The **Editor** has an access both to the online shop and to the administration tool. 

_**2.2. Functional requirement specification**_   
_**2.2.1. Use Case 1 (Accessing the system)**_    
The system is accessed through the internet from its initial URL. It loads all existent categories as tabs in the header. Two predefined tabs for Register and Login. If the user is logged in, these tabs are hidden and a greeting message is shown instead. 

_**2.2.2. Use Case 2 (Loading a category)**_   
Once a category is clicked items from these category are rendered, including a photo, an item metadata and description and additional information. The photo is located in the very left side of the product. The textual information is in the middle and its price - on the right side. The items are ordered by date of publishing in **descending order** (the newest - first). They need to be paged - ten items per page.   
_**2.2.2.1. Use case 2.1 (Items promotion)**_    
An item might be promoted, which requires alters in the price tag. <s>The promoted price should be listed in red using green color.</s> The promoted price should be listed in **different color and a promotion tag/label** is displayed above it as a superscript.   
_**2.2.2.2. Use case 2.2 (Adding to cart)**_  
There will be a shopping cart and a different use case describing it. The shopping cart requires **two more buttons** in the items list. A plus [+] and minus [-] which respectively adds and removes to/from cart the current item.   

_**2.2.3. Use Case 3 (Item filter)**_   
Since items list in category is raw, only ordered by date, the customer should be able to filter the items in that category to find that particular items that fit ones needs. Thus there should be drop down which indicates the available trades in this category and a pricing filter (from-to). **The filters should stack.** Once the customer chooses a trade, the products are filtered by this trade and a new drop down appears where one can select the available models by this trade in this category. Once one chooses a model, the items are filtered by trade and model. 
 







