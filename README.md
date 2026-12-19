# Library Book and Equipment Reservation API

## Project Overview

This project implements a serverless REST API for managing library book and equipment reservations using AWS services.

The API allows users to create, retrieve, update, and delete reservations. Reservation information is stored in Amazon DynamoDB, while AWS Lambda handles the backend logic and Amazon API Gateway exposes the API endpoints.

The infrastructure is provisioned using AWS CloudFormation.

## Architecture

The application uses the following AWS services:

- **Amazon API Gateway (HTTP API):** Exposes HTTP endpoints and routes incoming requests to the Lambda function.
- **AWS Lambda:** Executes the backend JavaScript code and processes CRUD operations.
- **Amazon DynamoDB:** Stores reservation records in a NoSQL database.
- **Amazon CloudWatch:** Stores Lambda execution logs for monitoring and troubleshooting.
- **AWS CloudFormation:** Automatically provisions and manages the required AWS resources.

### Request Flow

1. A client sends an HTTP request to an API Gateway endpoint.
2. API Gateway forwards the request to the Lambda function through an AWS_PROXY integration.
3. Lambda processes the request based on its HTTP method.
4. Lambda interacts with DynamoDB to perform the requested operation.
5. Lambda returns an HTTP response containing the result.
6. CloudWatch captures execution logs.

## Technologies Used

- AWS CloudFormation
- AWS Lambda
- Node.js 22.x
- Amazon API Gateway (HTTP API)
- Amazon DynamoDB
- Amazon CloudWatch
- AWS SDK for JavaScript (v3)

## Database Structure

**DynamoDB Table:** `${NamePrefix}-table`

The table uses `itemID` as its partition key.

| Attribute | Description |
|---|---|
| itemID | Unique identifier for a reservation (String) |
| ItemName | Name of the reserved book or equipment |
| itemAmount | Amount or quantity reserved |
| userName | Name of the user making the reservation |

The table uses the `PAY_PER_REQUEST` billing mode, meaning charges are based on actual read and write requests rather than provisioned capacity.

## API Endpoints

The API supports four CRUD operations.

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/reserve` | Creates a reservation |
| GET | `/reserve/{itemID}` | Retrieves a reservation |
| PUT | `/reserve/{itemID}` | Updates an existing reservation |
| DELETE | `/reserve/{itemID}` | Deletes an existing reservation |

### 1. Create Reservation (POST)

Creates a new reservation and stores the information in DynamoDB.

**Endpoint:**
`POST /reserve`

**Example JSON request:**

```json
{
  "itemID": "RES001",
  "ItemName": "Laptop",
  "itemAmount": 2,
  "userName": "John"
}
```

**Successful response (200):**

```json
{
  "message": "Reservation successful",
  "itemID": "RES001"
}
```

### 2. Retrieve Reservation (GET)

Retrieves a reservation using its unique itemID.

**Endpoint:**
`GET /reserve/RES001`

**Successful response (200):**

```json
{
  "itemID": "RES001",
  "ItemName": "Laptop",
  "itemAmount": 2,
  "userName": "John"
}
```

If the reservation does not exist, the API returns:

**Response (404):**

```json
{
  "message": "Reservation not found"
}
```

### 3. Update Reservation (PUT)

Updates an existing reservation using its itemID.

**Endpoint:**
`PUT /reserve/RES001`

**Example JSON request:**

```json
{
  "ItemName": "Projector",
  "itemAmount": 1,
  "userName": "John"
}
```

The Lambda function uses DynamoDB's `UpdateCommand` to update the reservation attributes.

A `ConditionExpression` ensures that an existing reservation must be present before the update can occur.

**Successful response (200):**

```json
{
  "message": "Reservation updated",
  "itemID": "RES001"
}
```

### 4. Delete Reservation (DELETE)

Deletes an existing reservation using its itemID.

**Endpoint:**
`DELETE /reserve/RES001`

The Lambda function uses DynamoDB's `DeleteCommand` to remove the reservation.

A `ConditionExpression` prevents deletion when the reservation does not exist.

**Successful response (200):**

```json
{
  "message": "Reservation deleted",
  "itemID": "RES001"
}
```

## Deployment Instructions

### Prerequisites

- An AWS account with access to AWS CloudFormation.
- An IAM role named `LabRole` with the necessary permissions for DynamoDB, Lambda, and CloudWatch Logs.
- The AWS Management Console or AWS CLI.

### Deploy Using AWS CloudFormation

1. Open the AWS Management Console.
2. Navigate to **CloudFormation**.
3. Select **Create Stack**.
4. Choose **With new resources (standard)**.
5. Upload the CloudFormation template.
6. Enter a stack name, for example:

   `LibraryReservationStack`

7. Configure the `NamePrefix` parameter if needed.
8. Proceed through the remaining configuration steps.
9. Acknowledge any required IAM capabilities.
10. Create the stack and wait until its status becomes `CREATE_COMPLETE`.

### Retrieve API Information

After deployment:

1. Open the CloudFormation stack.
2. Navigate to the **Outputs** tab.
3. Retrieve the following outputs:

| Output | Description |
|---|---|
| ApiUrl | Base URL for the reservation API |
| TableName | Name of the DynamoDB table |
| FunctionName | Name of the Lambda function |

The API URL can be used to send HTTP requests through Postman or another API client.

## Testing

The API can be tested using Postman.

For each request:

1. Select the appropriate HTTP method.
2. Enter the API URL and endpoint.
3. For POST and PUT requests, select **Body → raw → JSON**.
4. Enter the appropriate JSON payload.
5. Send the request and inspect the HTTP response.

Recommended test cases:

- Create a new reservation.
- Retrieve an existing reservation.
- Retrieve a reservation with an invalid itemID.
- Update an existing reservation.
- Attempt to update a nonexistent reservation.
- Delete an existing reservation.
- Attempt to delete a nonexistent reservation.

## Error Handling

The Lambda function uses a `try/catch` block to handle errors during request processing and DynamoDB operations.

| HTTP Status | Description |
|---|---|
| 200 | Request completed successfully |
| 400 | Invalid HTTP method or request |
| 404 | Reservation not found during GET |
| 500 | Internal server or execution error |

The update and delete operations also use DynamoDB condition expressions to prevent modifications to nonexistent records.

## AWS Resource Naming

Resources are named using the `NamePrefix` CloudFormation parameter.

For example, with the default prefix `library-reservation-1234567`:

- DynamoDB Table: `library-reservation-1234567-table`
- Lambda Function: `library-reservation-1234567-function`
- API Gateway: `library-reservation-1234567-api`

This makes it easier to identify and organize resources belonging to the project.

## Cleanup

To avoid unnecessary AWS charges after testing:

1. Navigate to AWS CloudFormation.
2. Select the deployed stack.
3. Choose **Delete**.
4. Confirm the deletion.

CloudFormation will remove the resources managed by the stack, including the DynamoDB table and Lambda function.

---

**Project Summary**

The Library Book and Equipment Reservation API demonstrates how AWS serverless services can work together to create a scalable backend application. By combining API Gateway, Lambda, and DynamoDB, the application supports CRUD functionality without requiring the management of traditional servers.
