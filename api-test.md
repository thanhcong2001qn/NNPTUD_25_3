# API Test Guide

## 1) Base URL

```txt
http://localhost:3000
```

## 2) Luong test de nghi

1. Tao product moi
2. Lay danh sach inventory de lay `inventoryId` va kiem tra inventory tu dong duoc tao
3. Add stock
4. Remove stock
5. Reservation
6. Sold
7. Get inventory by ID

## 3) APIs va JSON mau

### 3.1 Tao Product (tu dong tao Inventory)

- Method: `POST`
- URL: `/api/products`
- Body:

```json
{
  "name": "Ao thun basic",
  "price": 120000,
  "description": "Cotton 100%"
}
```

- Response (201):

```json
{
  "message": "Create product successful",
  "data": {
    "_id": "PRODUCT_ID",
    "name": "Ao thun basic",
    "price": 120000,
    "description": "Cotton 100%",
    "createdAt": "2026-03-25T10:00:00.000Z",
    "updatedAt": "2026-03-25T10:00:00.000Z",
    "__v": 0
  }
}
```

### 3.2 Get All Inventories (co join product)

- Method: `GET`
- URL: `/api/inventories`
- Body: khong co

- Response (200):

```json
{
  "data": [
    {
      "_id": "INVENTORY_ID",
      "product": {
        "_id": "PRODUCT_ID",
        "name": "Ao thun basic",
        "price": 120000,
        "description": "Cotton 100%"
      },
      "stock": 0,
      "reserved": 0,
      "soldCount": 0,
      "createdAt": "2026-03-25T10:00:00.000Z",
      "updatedAt": "2026-03-25T10:00:00.000Z",
      "__v": 0
    }
  ]
}
```

### 3.3 Get Inventory By ID (co join product)

- Method: `GET`
- URL: `/api/inventories/:id`
- Vi du URL: `/api/inventories/INVENTORY_ID`
- Body: khong co

- Response (200):

```json
{
  "data": {
    "_id": "INVENTORY_ID",
    "product": {
      "_id": "PRODUCT_ID",
      "name": "Ao thun basic",
      "price": 120000,
      "description": "Cotton 100%"
    },
    "stock": 7,
    "reserved": 1,
    "soldCount": 2,
    "createdAt": "2026-03-25T10:00:00.000Z",
    "updatedAt": "2026-03-25T10:10:00.000Z",
    "__v": 0
  }
}
```

### 3.4 Add Stock

- Method: `POST`
- URL: `/api/inventories/add-stock`
- Body:

```json
{
  "product": "PRODUCT_ID",
  "quantity": 10
}
```

- Response (200):

```json
{
  "message": "Add stock successful",
  "data": {
    "_id": "INVENTORY_ID",
    "stock": 10,
    "reserved": 0,
    "soldCount": 0
  }
}
```

### 3.5 Remove Stock

- Method: `POST`
- URL: `/api/inventories/remove-stock`
- Body:

```json
{
  "product": "PRODUCT_ID",
  "quantity": 2
}
```

- Response (200):

```json
{
  "message": "Remove stock successful",
  "data": {
    "_id": "INVENTORY_ID",
    "stock": 8,
    "reserved": 0,
    "soldCount": 0
  }
}
```

### 3.6 Reservation (giam stock, tang reserved)

- Method: `POST`
- URL: `/api/inventories/reservation`
- Body:

```json
{
  "product": "PRODUCT_ID",
  "quantity": 3
}
```

- Response (200):

```json
{
  "message": "Reservation successful",
  "data": {
    "_id": "INVENTORY_ID",
    "stock": 5,
    "reserved": 3,
    "soldCount": 0
  }
}
```

### 3.7 Sold (giam reserved, tang soldCount)

- Method: `POST`
- URL: `/api/inventories/sold`
- Body:

```json
{
  "product": "PRODUCT_ID",
  "quantity": 2
}
```

- Response (200):

```json
{
  "message": "Sold successful",
  "data": {
    "_id": "INVENTORY_ID",
    "stock": 5,
    "reserved": 1,
    "soldCount": 2
  }
}
```

## 4) Error JSON mau thuong gap

### 4.1 Quantity khong hop le

```json
{
  "message": "quantity must be a positive integer"
}
```

### 4.2 Product ID khong hop le

```json
{
  "message": "product must be a valid ObjectId"
}
```

### 4.3 Khong du stock khi remove/reservation

```json
{
  "message": "Inventory not found by product or stock is not enough"
}
```

### 4.4 Khong du reserved khi sold

```json
{
  "message": "Inventory not found by product or reserved is not enough"
}
```
