This code is for review 

This use cart and orders table 

API Endpoints
Cart APIs
1. Add Item to Cart

POST /cart

Request Body

{
  "serviceId": 1,
  "quantity": 2,
  "userId": 10
}

Response

Item added to cart successfully
2. Update Cart by UserId

PUT /cart/updatebyUserId/<userId>

Request Body

{
  "quantity": 5
}
3. Increase Quantity

PUT /cart/increase/<id>

4. Decrease Quantity

PUT /cart/decrease/<id>

5. Get Cart Item

GET /cart/<id>

Order APIs
6. Create Order

POST /order

Request Body

{
  "cartId": 1,
  "userId": 10
}
7. Update Payment Status

PUT /orderp/<id>

Sets payment status to paid.

8. Update Delivery Status

PUT /orderD/<id>

Sets order status to delivered.

9. Get Orders by User

GET /getorderbyuser/<userId>

Returns all orders for a user.