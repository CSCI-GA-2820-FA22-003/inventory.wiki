# Inventory service

## Schema
```
- product_id: int: pk
- name: str
- condition: enum {"new", "refurbished", "return"}: pk (default: new)
- quantity: int (default: 0)
- reorder_quantity: int (default: 0)
- restock_level: int (default: 0)
- created_at: datetime
- updated_at: datetime
```

## Running and testing instructions

Start the server with the command line `flask run` is the project source directory.
Use the Postman collection [here](https://drive.google.com/file/d/1wSYoq8DPg0hr0spHzS9AxRHpN-LQKhzt/view?usp=sharing) to test the application.

## Endpoints

### `POST /inventory-record`

Create an inventory record.

#### Request body
```
{
    "product_id": 2,
    "condition": "return",
    "name": "laptop",
    "quantity": 20,
    "reorder_quantity": 15,
    "restock_level": 3
}
```
```
{
    "product_id": 2,
    "name": "laptop"
}
```
The fields `condition`, `quantity`, `reorder_quantity` and `restock_level` are optional. If not passed, they assume default values of `NEW`, `0`, `0` and `0` respectively.

#### Response
Created record
```
{
    "product_id": 2,
    "condition": "return",
    "name": "laptop",
    "quantity": 20,
    "reorder_quantity": 15,
    "restock_level": 3
}
```
The created record is returned in the response.

### `GET /inventory-records/{product_id}`

#### Request

```
{
    "product_id": 2,
    "condition": "new"
}
```

#### Response
```
{
    "product_id": 2,
    "condition": "new",
    "name": "laptop",
    "quantity": 20,
    "reorder_quantity": 15,
    "restock_level": 3
}
```
The record that matches the keys `product_id` and `condition` is returned in the response.

### `GET /inventory-records`

List all inventory records.

#### Response
```
[
    {
	"condition": "return",
	"name": "laptop",
	"product_id": 2,
	"quantity": 20,
	"reorder_quantity": 15,
	"restock_level": 3
    }
]
```
The list of inventory records is returned in the response.

### `PUT /inventory-records/{product_id}`

Update an inventory record.

#### Request
```
{
    "product_id": 2,
    "condition": "new",
    "quantity": 2,
    "reorder_quantity": 1,
    "restock_level": 3
}
```
Find an inventory record by `product_id` and `condition`. The fields `quantity`, `reorder_quantity`, `restock_level` and `name` are updateable and optional.

#### Response
```
{
    "product_id": 2,
    "condition": "new",
    "name": "laptop",
    "quantity": 2,
    "reorder_quantity": 1,
    "restock_level": 3
}
```
Update the fields of existing record with the passed values. Return the updated record in the response.

### `DELETE /inventory-records/{product_id}`

Delete inventory record.

#### Request
```
{
    "product_id": 2,
    "condition": "new"
}
```

#### Response
```
{
    "product_id": 2,
    "condition": "new",
    "name": "laptop",
    "quantity": 20,
    "reorder_quantity": 15,
    "restock_level": 3
}
```
The record that matches the keys `product_id` and `condition` is returned in the response.