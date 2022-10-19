# Inventory service

## Schema
```
- product_id: int
- name: str
- condition: enum {"new", "refurbished", "return"}
- quantity: int
- reorder_quantity: int
- restock_level: int
- created_at: datetime
- updated_at: datetime
```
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
#### Error codes handled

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
The record that matches the keys `product_id` and `condition` is returned.

#### Error codes handled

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
#### Error codes handled

### `/update`
### `DELETE /inventory-records/{product_id}`

Delete inventory record.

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
The record that matches the keys `product_id` and `condition` is returned.

#### Error codes handled

