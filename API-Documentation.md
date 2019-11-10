# Authentication

All endpoints need an authentication, just set `clientId` key on [Request Header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers):

```
clientId:CLIENT_ID
```

# Transactions

### `[GET] /transactions`

Returns a list of transactions.

**Query Params**

| Name | Type | Description | Example |
|------|------|-------------|---------|
| page | int | Page number  | `1` |
| limit | int | Items per page  | `5` |

**Response**

```json
{
    "transactions": [
        {
            "id": 1,
            "clientId": 1,
            "description": "Lightsaber",
            "value": 1540.9,
            "paymentMethod": "credit",
            "cardNumberLastDigits": 3083,
            "cardHolderName": "Luke Skywalker",
            "cardExpiry": "06/21",
            "createdAt": "2019-11-08T08:31:43.294Z"
        },
        ...
    ]
}
```

### `[POST] /transactions`

Processing/create a transaction.

**Body Params**

| Name | Type | Description | Example |
|------|------|-------------|---------|
| description | string | Transaction description | `"Lightsaber"`
| value | float | Transaction value | `1540.90`
| paymentMethod | paymentMethod | Payment methods | `"credit"`
| cardNumber | string | Card Number | `"5115078914143083"`
| cardHolderName | string | Card holder name | `"Luke Skywalker"`
| cardExpiry | string | Card expiry date | `"06/21"`
| cvv | integer | CVV | `404`

**Response**

```json
{
    "transaction": {
        "id": 25,
        "clientId": 1,
        "description": "Lightsaber",
        "value": 1540.9,
        "paymentMethod": "credit",
        "cardNumberLastDigits": 3083,
        "cardHolderName": "Luke Skywalker",
        "cardExpiry": "06/21",
        "createdAt": "2019-11-10T04:34:50.694Z"
    }
}
```

# Balance

### `[GET] /balance`

Returns the client's balance.

**Response**

```json
{
    "balance": {
        "receivable": 2927.71,
        "available": 112.93
    }
}
```