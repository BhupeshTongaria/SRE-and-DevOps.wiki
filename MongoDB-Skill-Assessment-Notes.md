## Table of Contents
0. [Overview of MongoDB](#Overview-of-MongoDB)
1. [Security](#security)
2. [Server Interactions](#server-interactions)
3. [Querying Documents](#querying-documents)
4. [Document Design](#document-design)
5. [Write Operations](#write-operations)
6. [Optimization](#optimization)
7. [Modeling Relationships](#modeling-relationships)
8. [Aggregation](#aggregation)

---
## Overview of MongoDB:

### What is MongoDB?
MongoDB is a NoSQL database that stores data in a flexible, JSON-like format called BSON, allowing for unstructured and semi-structured data.

### Why Use MongoDB?
- **Flexible Schema**: Easily change data structure without downtime.
- **Scalability**: Supports horizontal scaling for large datasets and high traffic.
- **High Performance**: Fast data access and real-time analytics.
- **Rich Query Language**: Enables complex queries and aggregations.

### Where is MongoDB Used?
- **Web Applications**: Dynamic websites and web services.
- **Big Data Applications**: Handling large volumes of unstructured data.
- **Mobile Applications**: Quick data retrieval for mobile backends.
- **IoT Applications**: Managing diverse data from connected devices.

### How is MongoDB Used?
1. **Installation**: On local servers or cloud platforms (e.g., MongoDB Atlas).
2. **Data Modeling**: Define collections and documents.
3. **CRUD Operations**: Create, Read, Update, Delete data.
4. **Querying**: Use MongoDB’s query language for data manipulation.
5. **Indexing**: Optimize performance with indexes.

### Who Uses MongoDB?
- **Startups**: For rapid development.
- **Enterprises**: Companies like eBay and Adobe for large datasets.
- **Developers**: Frontend and backend developers for data management.

### Why Should I Care?
- **In-Demand Skill**: MongoDB expertise is sought after in the job market.
- **Future-Proof Technology**: Prepares you for modern data management challenges.
--------------------------------------------------------------------------------------------
## Security
- **Authentication**: Verifying user identity.
  - Use `db.createUser()` to create users with roles.
  - Example:
    ```javascript
    db.createUser({
      user: "username",
      pwd: "password",
      roles: [{ role: "readWrite", db: "databaseName" }]
    });
    ```

- **Authorization**: Granting access to specific resources based on roles.

- **Encryption**: Data encryption at rest and in transit.
  - Enable TLS/SSL for secure connections.

- **Auditing**: Monitor database actions using auditing features.

---

## Server Interactions
- **Connecting to MongoDB**:
  - Use MongoDB shell:
    ```bash
    mongo --host <hostname> --port <port> -u <username> -p <password>
    ```

- **Database Operations**:
  - List databases:
    ```javascript
    show dbs
    ```
  - Switch to a database:
    ```javascript
    use databaseName
    ```

- **Checking Server Status**:
  - View server status and statistics:
    ```javascript
    db.serverStatus()
    ```

---

## Querying Documents
- **Basic Query**:
  ```javascript
  db.collectionName.find({ field: "value" })
  ```

- **Field Projection**:
  ```javascript
  db.collectionName.find({ field: "value" }, { fieldToReturn: 1 })
  ```

- **Query Operators**:
  - Comparison operators: `$eq`, `$gt`, `$lt`, etc.
  - Logical operators: `$and`, `$or`, `$not`.

- **Regular Expressions**:
  ```javascript
  db.collectionName.find({ field: { $regex: /pattern/ } })
  ```

---

## Document Design
- **Schema Design**: Use embedded documents for related data.
  - Example:
    ```json
    {
      "_id": 1,
      "name": "John Doe",
      "address": { "street": "123 Main St", "city": "Anytown" }
    }
    ```

- **Normalization vs. Denormalization**:
  - Normalize to reduce data redundancy.
  - Denormalize for read-heavy applications.

- **BSON Types**: Understand different BSON types (e.g., `ObjectId`, `Date`, `Array`).

---

## Write Operations
- **Insert Documents**:
  ```javascript
  db.collectionName.insertOne({ field: "value" })
  db.collectionName.insertMany([{ field: "value1" }, { field: "value2" }])
  ```

- **Update Documents**:
  ```javascript
  db.collectionName.updateOne({ field: "value" }, { $set: { fieldToUpdate: "newValue" } })
  db.collectionName.updateMany({ field: "value" }, { $set: { fieldToUpdate: "newValue" } })
  ```

- **Delete Documents**:
  ```javascript
  db.collectionName.deleteOne({ field: "value" })
  db.collectionName.deleteMany({ field: "value" })
  ```

---

## Optimization
- **Indexes**: Improve query performance.
  - Create an index:
    ```javascript
    db.collectionName.createIndex({ field: 1 }) // 1 for ascending, -1 for descending
    ```

- **Query Optimization**:
  - Use `.explain()` to analyze query execution.
  - Example:
    ```javascript
    db.collectionName.find({ field: "value" }).explain("executionStats")
    ```

- **Sharding**: Distribute data across multiple servers for horizontal scaling.

---

## Modeling Relationships
- **Embedding vs. Referencing**:
  - Embed related documents for tight coupling.
  - Reference documents for loose coupling.
  - Example of referencing:
    ```json
    {
      "_id": 1,
      "name": "John Doe",
      "orders": [ { "$ref": "orders", "$id": 123 } ]
    }
    ```

- **Relationships**:
  - One-to-One, One-to-Many, Many-to-Many relationships.

---

## Aggregation
- **Aggregation Pipeline**: Process data records and return computed results.
  - Basic syntax:
    ```javascript
    db.collectionName.aggregate([
      { $match: { field: "value" } },
      { $group: { _id: "$groupField", total: { $sum: "$valueField" } } }
    ])
    ```

- **Common Stages**:
  - `$match`: Filter documents.
  - `$group`: Group documents by a specified field.
  - `$sort`: Sort documents.
  - `$project`: Reshape documents.

- **Using `$lookup` for Joins**:
  ```javascript
  db.orders.aggregate([
    {
      $lookup: {
        from: "customers",
        localField: "customerId",
        foreignField: "_id",
        as: "customerDetails"
      }
    }
  ])
  ```

---