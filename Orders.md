## Create PO
Creates PO based on provided prams.
### Authentication
Requires API KEY
### URL
`POST /api/v1/CreatePO`
### Request Form Data
| Parameter     | Type   | Description                         | Requirement Type |
| ------------- | ------ | ----------------------------        | ---------------- |
| api_key       | string | api_key issued by vendor            | Required         |
| order_no      | string | order number                        | Required         |
| reference     | string | reference number                    | Optional         |
| delivery_date | string | date to deliver if not immediately. | Required         |
| customer      | array  | array with customer details         | Required         |
| delivery_date | string | po number from customer             | Required         |
| delivery_date | string | po number from customer             | Required         |
### _Example Request_
```
{
  "api_key":"XXXXXXXXXXX",
  "order_no":"123456789",
  "reference":"Website Order",
  "delivery_date":"2023-07-10 10:00:00",
  "customer":["customer"]
}
```
### Response Parameters
| Parameter     | Type   | Description                  | Requirement Type |
| ------------- | ------ | ---------------------------- | ---------------- |
| api_key       | string | api_key issued by vendor     | Required         |
| po_no         | string | po number from customer      | Required         |
### _Example Response_
`            `