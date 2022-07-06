MVPs:
- User authentication 
- Pet index page 
- Filter animals by trait 
- Pet adoption cart - full CRUD 
- User comments or reviews - create and show

Models and Schemas:
### User
|          | type   | required
|----------|--------|----------|
| name     | string | true     |
| email    | string | true     |
| password | string | true     |

### Pets
|             | type   | required |
|-------------|--------|----------|
| name        | string | true     |
| petType     | string | true     |
| description | string | true     |
| price       | number | false    |
| image_url   | string | false    |

### Cart Items
|          | type     | required |
|----------|----------|----------|
| petId    | ObjectId | false    |
| quantity | number   | true     |
| price    | number   | true     |
| total    | number   | true     |

### Cart
  - User ID
  - Array of pet ids