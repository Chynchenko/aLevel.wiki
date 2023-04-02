## Створення машини
* Тип запиту: POST
*  URL: /cars
*  Body:
{
  "brand": "string",
  "color": "string",
  "price": 0
}
* Response:
{
  "id": "string",
  "brand": "string",
  "color": "string",
  "price": 0
}
* Код відповіді: 201 CREATED

## Інформація про машину
* Тип запиту: GET
* URL: /stores/{storeId}/cars/{carId}
* Parameters:
storeId - id магазину
carId - id машини
* Response:
{
  "id": "string",
  "brand": "string",
  "color": "string",
  "price": 0,
  "storeId": "string"
}
* Код відповіді: 200 OK
## Оновлення профілю користувача
* Тип запиту: PUT
* URL: /users/{userId}
* Parameters:
userId - id користувача
* Body:
{
  "name": "string",
  "email": "string",
  "password": "string"
}
* Код відповіді: 204 NO CONTENT
## Видалення машини з замовлення
* Тип запиту: DELETE
* URL: /orders/{orderId}/cars/{carId}
* Parameters:
orderId - id замовлення
carId - id машини
* Код відповіді: 204 NO CONTENT
## Помилка сервера
* Тип запиту: GET
* URL: /cars
* Код відповіді: 500 INTERNAL SERVER ERROR
## Помилка доступу
* Тип запиту: PUT
* URL: /users/{userId}
* Parameters:
userId - id користувача
* Body:
{
  "name": "string",
  "email": "string",
  "password": "string"
}
* Код відповіді: 403 FORBIDDEN