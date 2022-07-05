MVPs:
- User authentication 
- Pet index page 
- Filter animals by trait 
- Pet adoption cart - full CRUD 
- User comments or reviews - create and show

Models and Schemas:
* User
  - Name
  - Email
  - Cart: CartID
* Pets
  - Name
  - Type
  - Description
  - Price
* Carts
  - User ID
  - Array of pet ids