## Create
The details that will need to be transmitted to create or update an order.
### Authentication
Requires API KEY within the JSON Code.
### URL
`POST /api/v1/Order`
### Request Form Data
| Parameter     | Type   | Description                         | Requirement Type |
| ------------- | ------ | ----------------------------        | ---------------- |
| api_key       | string | api_key issued by vendor            | Required         |
| method        | string | this should be either **insert** or **update**. | Required         |
| order_no      | string | order number                        | Required         |
| reference     | string | reference number                    | Optional         |
| delivery_date | string | date to deliver if not immediately. | Optional         |
| customer      | array  | array with customer details         | Required         |
| prepayment    | array  | array with payment details          | Required         |
| supplier      | string | supplier ref                        | Required         |
### _Example Request_
```
{
"api_key":"XXXXXXXXXXX",
"method":"insert",
"order_no":"123456",
"reference":"Website Order",
"delivery_date":"2023-07-10 10:00:00",
"customer":
   {
   "customer_no":"WEB5666",
   "customer_san":"25412566",
   "customer_ref":"Tear Two"
   },
"prepayment":
  {
  "pay_type":"VISA",
  "pay_value":"100.00",
  "pay_ref":"9837498327423-3242342-234234-234"
  },
"supplier_no":"87865",
"freight_no":"2344",
"freight_value":"25.00",
"stock_point":"Auckland",
"head_note":"",
"tail_note":"",
"internal_note":"",
"detail":[
   {
   "line_no":"1",
   "sku":"123456",
   "description":"The little toy box.",
   "quantity":"10",
   "unit_price":"100.00",
   "discount_pc":"12",
   "line_note":"This is a line note"
   }
  ]
}
```
### Response Parameters
| Parameter     | Type   | Description                  | Requirement Type |
| ------------- | ------ | ---------------------------- | ---------------- |
| tx_no | string | transaction number or unique code issued by vendor   | Required         |
| tx_key | string | a unique key that is assigned to this tx that will take the place of the API key  | Required         |
| status | string | plane text status [SUCCESS,FAIL,ERROR]      | Required         |
| code | string | http code for the tx      | Required         |
| rx_api | string | API url to send future updates to  | Required         |
### _Example Response_
```
{
"tx_no":"343342234",
"tx_key":"XXXXXXXXXX",
"status":"SUCCESS",
"code":"200",
"rx_api":"https://api....co.nz/api/RXApi"
}
```
## Order Status Updates
Sends a status update about the PO to the rx_api endpoint.
### Authentication
Requires API KEY
### URL
`POST /api/v1/UpdatePO`
### Request Form Data
| Parameter     | Type   | Description                         | Requirement Type |
| ------------- | ------ | ----------------------------        | ---------------- |
| api_key       | string | api_key issued by vendor            | Required         |
| order_no      | string | order number                        | Required         |
| reference     | string | reference number                    | Optional         |
| delivery_date | string | date to deliver if not immediately. | Optional         |
| customer      | array  | array with customer details         | Required         |
| prepayment    | array  | array with payment details          | Required         |
| supplier      | string | supplier ref                        | Required         |
### _Example Request_
```
{
"api_key":"XXXXXXXXXXX",
"order_no":"123456",
"reference":"Website Order",
"delivery_date":"2023-07-10 10:00:00",
"customer":
   {
   "customer_no":"WEB5666",
   "customer_san":"25412566",
   "customer_ref":"Tear Two"
   },
"prepayment":
  {
  "pay_type":"VISA",
  "pay_value":"100.00",
  "pay_ref":"9837498327423-3242342-234234-234"
  },
"supplier_no":"87865",
"freight_no":"2344",
"freight_value":"25.00",
"stock_point":"Auckland",
"head_note":"",
"tail_note":"",
"internal_note":"",
"detail":[
   {
   "line_no":"1",
   "product_id":"123456",
   "barcode":"9837498327423",
   "description":"The little toy box.",
   "quantity":"10",
   "unit_price":"100.00",
   "discount_pc":"12",
   "line_note":"This is a line note"
   }
  ]
}
```
### Response Parameters
| Parameter     | Type   | Description                  | Requirement Type |
| ------------- | ------ | ---------------------------- | ---------------- |
| tx_no | string | transaction number or unique code issued by vendor   | Required         |
| status | string | plane text status [SUCCESS,FAIL,ERROR]      | Required         |
| code | string | http code for the tx      | Required         |
| rx_api | string | API url to send future updates to  | Required         |
### _Example Response_
```
{
"tx_no":"343342234",
"status":"SUCCESS",
"code":"200",
"rx_api":"https://api....co.nz/api/RXApi"
}
```