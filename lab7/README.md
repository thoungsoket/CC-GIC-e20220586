# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** THOUNG SOKET
- **Student ID:** e20220586
- **Learner Lab user name:** user5623376=THOUNG_SOKET
- **Date completed:** 26 December 2026

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

**Invoke URL:**
https://nd056jndgh.execute-api.us-east-1.amazonaws.com/v1

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

### 1. Apple / Red and Apple / Green are two separate items. Why does DynamoDB accept two items with the same Name?

Because DynamoDB uses a composite primary key. Name is the partition key and Color is the sort key. The same Name can exist if the Color is different.

### 2. Your API's GET method sends a POST request to DynamoDB. Explain why.

The client uses GET to request data, but DynamoDB uses POST for its GetItem operation. API Gateway converts the GET request into a POST request to DynamoDB.

### 3. What does a mapping template do? Use your GET template as the example: where does each value come from?

A mapping template converts the client request into the JSON format required by DynamoDB.

- TableName is defined as Fruits.
- Name comes from the URL path parameter.
- Color comes from the URL query parameter.
- S represents the String data type.

### 4. What happened when you called GET /fruit/Apple without the color parameter? Why?

I received HTTP status 200, but the response contained a ValidationException. This happened because Color was empty. DynamoDB needs both Name and Color to find an item. The API did not map the DynamoDB error to a separate HTTP error status.

### 5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

- Advantage: It reduces cost and complexity because no additional server or Lambda function is needed.
- Limit: It is difficult to implement complex business logic.

## Problems and how I solved them

My CloudShell session disconnected while creating the Python script. I reconnected and ran the script again successfully.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.