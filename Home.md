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

### `/create`
### `/read`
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


### `/update`
### `/delete`
### `/reorder`
