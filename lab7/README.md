# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** THOUNG SOKET
- **Student ID:** e20220586
- **Learner Lab user name:** user5623376=THOUNG_SOKET
- **Date completed:** 26 December 2026

---

## 1. DynamoDB table

[Fruits table](images/01-dynamodb-table.png)

## 2. Table items

[Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

[API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

[GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

[POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

[GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

[Stage v1](images/07-stage.png)

- **Invoke URL:** `https://nd056jndgh.execute-api.us-east-1.amazonaws.com/v1`

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

### 1. Apple / Red and Apple / Green are two separate items. Why does DynamoDB accept two items with the same Name?

**Answer:** DynamoDB uses Name as the partition key and Color as the sort key. Together, they form a composite primary key. The two items have the same Name but different Color values, so they are separate items.

### 2. Your API's GET method sends a POST request to DynamoDB. Explain why.

**Answer:** DynamoDB uses POST requests for its GetItem operation. API Gateway receives a GET request from the client and converts it into a POST request to DynamoDB.

### 3. What does a mapping template do? Use your GET template as the example: where does each value come from?

**Answer:** A mapping template converts the API request into the JSON format that DynamoDB needs.

- TableName is set to Fruits.
- Name comes from the name path parameter.
- Color comes from the color query parameter.
- S means the value is a string.

### 4. What happened when you called GET /fruit/Apple without the color parameter? Why?

**Answer:** API Gateway returned HTTP status 200, but the response body contained a ValidationException. DynamoDB needs both Name and Color to identify an item. Without the color parameter, the Color key was empty.

### 5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

**Answer:** One advantage is that I do not need to manage a server or Lambda function, which reduces complexity.

One limitation is that it is difficult to implement complex business logic using only mapping templates.

## Problems and how I solved them

My CloudShell session disconnected while I was creating the Python script. I reconnected to CloudShell and ran the script again successfully.


## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
