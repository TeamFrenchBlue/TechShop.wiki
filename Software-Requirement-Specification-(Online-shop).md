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

_**2.2.4. Use Case 4 (Shopping cart)**_
The shopping cart should be accessed from the header menu. It consist of all items that has clicked [+] button. Once an item is added into the shopping cart, it **stays there with the price taken in the time of adding**. For instance, an active promotion might end inbetween the adding to cart and checking out the cart, but the item is bought with the active promotion. The grid view in the shopping cart follows the standards from the category list view. **Photo - information - price [-]**. Clicking on [-] will remove the item from the cart. Removing form cart should require a confirmation, since the customer might accidentally remove a promoted item. There should be a **checkout button** both on the top and on the bottom. Clicking it **orders the items** in the cart and clears it. **If the customer does not checkout its cart for more than one hour, it should be cleared automatically.**

_**2.2.5. Use Case 5 (Administration)**_   
Since the project is divided in two parts, thus an administration panel is required for the editor's purpose. The administration panel consist of the basic CRUD operations regarding the backend data, which are products and their respective metadata - categories, models and trades.   
_**2.2.5.1. Use case 5.1. (Add product wizard)**_     
A product can be added to existing model, which is related to existing trade, which is in an existing category. Once the editor clicks "Add product", a category drop down appears and a button "Add category". The editor can choose from existing category or creating new category. After selecting the category (either the newly created, or the existing one), a drop down with the existing trades appear and a button "Add trade". The logic is the same as above. After choosing a trade, a Model drop down following the same logic appears. After a model is chosen, the editor is provided the opportunity to set price for this product, description and Image URL. Then a button "Add product" appears and could be clicked in order to add the product with its metadata.    
_**2.2.5.2. Use Case 5.2. (Edit product)**_    
A product can be edited from the normal screen. If the user is administrator, an additional button after the [+] [-] buttons for editing this product appears. Once it's clicked, fields for editing the Description, Image URL and Price appear and a drop down with the model, trade and category. If the category is changed, the trade and model drop downs are cleared, so the editor should provide trade in this category, then a model in this trade.

### 3. Technical Requirement Specification ###
_**3.1. Use Case 1 (Initial access) [GET /]**_   
Accessing "/" returns information about categories and optionally logged user if headers with session token are sent. The client consumes names for rendering and IDs for later access.

_**3.2. Use Case 2 (Category) [GET /categories/{id}]**_   
Accessing "/categories/{id}" returns available trades and available items as separated key objects. Trades are ordered alphabetically, items - by date of publishing DESC. Optional parameters for items per page and particular page should implement pagination of the returned resultset. Optional parameters for model ID and price range should implement filtering.

_**3.3. Use Case 3 (Trades, Models) [GET /trades/{id}]**_   
Accessing "/trades/{id}" returns trade metainformation along with its available models.

_**3.4. Use Case 4 (Add to cart) [POST /cart/]**_   
POSTing to "/cart/" with a body consisting of the product metainformaion, should add this product to the shopping cart.

_**3.5. Use Case 4 (Remove from cart) [DELETE /cart/{id|productId}]**_
There are two ways for remove an item from cart. From the global product grid view, where we do not have information about the cart and from the cart itself. If an item is removed from the global grid, a **productId** argument is sent along with the authentication headers. A validation whether this user has this product in the cart is performed, and if it's validated - the FirstOrDefault is removed.  
On the other hand, if **id** argument is provided, an authentication validation is performed and a single entry is deleted by id.

_**3.6. Use Case 6 (Clearing the cart)**_   
This is not part of the public API. A background job should scan if the currently logged user has expired shopping cart e.g. items that stay there for more than an hour and clear it. The job could be triggered upon refresh by the main controller.

_**3.7. Use Case 7 (Checkout the cart) [POST /orders/]**_   
The GUID for the current transaction is inserted into orders, the quantities are removed from the availabilities and the status in the cart is changed to the next in the cart workflow. A validation for quantities and GUID<->user relation in cart should be performed.
