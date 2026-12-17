# Cloud Lab 7 Submission — API Gateway and DynamoDB

Lab instructions: [Cloud Lab 7 — Developing RESTful Microservices with API Gateway and DynamoDB](https://github.com/RathpiseyAlpha/ITC-I5GIC-CC/blob/main/labs/lab7/lab7-instruction.md)

- **Student name:** Huy Chanchhinghoir
- **Student ID:** e20221469
- **Learner Lab user name:** voclabs/user5619305=HUY_CHANCHHINGHOIR
- **Date completed:** 2026-12-17

---

## 1. DynamoDB table

The table `Fruits` in `us-east-1`, with the partition key `Name` (String), the sort key `Color` (String) and the status *Active*.

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

**Explore table items** after running [populate_table.py](populate_table.py) in CloudShell: the three items `Apple / Red / Sweet`, `Apple / Green / Sour` and `Lemon / Yellow / Sour`.

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

The REST API `FruitsAPI` (Regional) with the resource `/fruit` and its **POST** method, and the child resource `/fruit/{name}` with its **GET** method. Both methods use the integration type **AWS service** (DynamoDB) with the execution role `LabRole`.

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

The **Integration request** of `GET /fruit/{name}`: action `GetItem`, HTTP method `POST`, the path parameter `name` mapped from `method.request.path.name`, the query string `color` mapped from `method.request.querystring.color`, and the `application/json` mapping template:

```json
{
    "TableName": "Fruits",
    "Key": {
        "Name": {
            "S": "$input.params('name')"
        },
        "Color": {
            "S": "$input.params('color')"
        }
    }
}
```

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

`python3 add_fruit.py` sends the payload `{"name": "Grapes", "color": "Green", "flavor": "Sour"}` to `POST /fruit`. `PutItem` returns an empty object `{}` on success, then the script's `GET /fruit/Grapes?color=Green` returns the new item.

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

`python3 get_fruit.py` calls `GET /fruit/Apple?color=Red`. The API returns the item as DynamoDB stores it, with each value wrapped in its type (`"S"` for String):

```json
{
    "Item": {
        "Flavor": { "S": "Sweet" },
        "Name": { "S": "Apple" },
        "Color": { "S": "Red" }
    }
}
```

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

The stage `v1` and its **Invoke URL** `https://lnzgtpjtpj.execute-api.us-east-1.amazonaws.com/v1`.

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

No script contains an access key, secret key or session token: they ran in CloudShell, which provides the Learner Lab credentials.

---

## Questions

### 1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?

The table has a **composite primary key**: the partition key `Name` **and** the sort key `Color`. An item is identified by the pair of both values, not by `Name` alone. `Apple / Red` and `Apple / Green` have the same partition key but a different sort key, so their primary keys are different and DynamoDB stores them as two items. Both are stored in the same partition (chosen from the hash of `Name`) and sorted by `Color` inside it.

A second `put_item` with `Apple / Red` again would not add a third item: it would **replace** the existing `Apple / Red` item, because the full key is the same.

### 2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.

The `GET` belongs to **my** API: it is what the client sends to API Gateway. The request from API Gateway to DynamoDB is a different request, and it must follow the **DynamoDB API**. DynamoDB's API is not a REST API with one URL per item: every action (`GetItem`, `PutItem`, `Query`, …) is an HTTPS **POST** to the same endpoint, with the action name in the `X-Amz-Target` header and the parameters (`TableName`, `Key`) as JSON in the **request body**. A GET has no body, so it could not carry these parameters. API Gateway therefore translates the client's `GET /fruit/Apple?color=Red` into a `POST` with the `GetItem` action and the JSON body built by the mapping template.

### 3. What does a mapping template do? Use your GET template as the example: where does each value come from?

A mapping template is a script, written in the Velocity Template Language (VTL), that API Gateway runs on the **integration request** to transform the client's request into the payload the back end expects. Here the client sends only a URL, and `GetItem` expects a JSON body, so the template builds that body:

| Value in the template | Where it comes from |
|---|---|
| `"TableName": "Fruits"` | A constant written in the template |
| `"Name": {"S": "$input.params('name')"}` | The `{name}` **path parameter** of the URL: `Apple` in `/fruit/Apple` |
| `"Color": {"S": "$input.params('color')"}` | The `color` **query string parameter**: `Red` in `?color=Red` |
| `"S"` | A constant: the DynamoDB type String, the type of both key attributes |

For `GET /fruit/Apple?color=Red`, DynamoDB receives `{"TableName": "Fruits", "Key": {"Name": {"S": "Apple"}, "Color": {"S": "Red"}}}`.

### 4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?

The request was **not** rejected by API Gateway, even though `color` is marked **Required**. The API answered with a DynamoDB error instead of an item:

```json
{
    "__type": "com.amazon.coral.validate#ValidationException",
    "message": "One or more parameter values are not valid. The AttributeValue for a key attribute cannot contain an empty string value. Key: Color"
}
```

Why:

- **Required** alone does not validate anything: API Gateway checks it only when the method has a **request validator** (for example *Validate query string parameters and headers*), and the method's request validator was left at *None*. So the request was passed on to the integration.
- The parameter is missing, so `$input.params('color')` returns an empty string, and the template sent `"Color": {"S": ""}`.
- `GetItem` needs the **full** primary key, `Name` and `Color`, and a key attribute cannot be empty, so DynamoDB rejected the request with `ValidationException`.
- The integration response was left at its default, which maps every back-end answer to **200**, so the client got the error body with the status 200.

With a request validator, API Gateway would reject the request itself with `400 Bad Request` and the message `Missing required request parameters: [color]`, before calling DynamoDB.

### 5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

**Advantage:** less to build, run and pay for. There is no code to write, deploy or patch, no Lambda invocation and no cold start, so each request is faster and cheaper (only API Gateway and DynamoDB are billed), and both services scale automatically.

**Limit:** the only logic available is what a VTL mapping template can do. Validation, business rules, calls to other services or reshaping the response are hard or impossible. The client also sees DynamoDB's own format: the typed JSON (`{"S": "Apple"}`) and DynamoDB's error messages, returned with the status 200 unless integration responses are configured, and the API is tightly coupled to the table's structure.

## Problems and how I solved them (optional)

- **CloudShell did not start at first:** it showed *Unable to create the environment*. I ran `populate_table.py` on my own PC instead, with the Learner Lab credentials from **AWS Details → AWS CLI** in `~/.aws/credentials` (never in the script). CloudShell worked again later, and I used it for `get_fruit.py` and `add_fruit.py`.
- **`InvalidSignatureException: Signature expired`:** my PC clock was 7 hours behind, and AWS rejects a signed request more than 5 minutes off its own time. I turned on **Set time automatically** in Windows and synced the clock, then the script worked.

## AI note (optional)

## Clean up

- [ ] `FruitsAPI` deleted.
- [ ] `Fruits` table deleted.
