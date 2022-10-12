# Inventory service

## Schema
```
- id: int
- name: str
- status: enum {"new", "refurbished", "return"}
- quantity: int
- reorder_quantity: int
- restock_level: int
- created_at: datetime
- updated_at: datetime
```
## Endpoints

### `/create`
### `/read`
### `/list`
### `/update`
### `/delete`
### `/reorder`
