# Databricks Integration Guide for Leaf

This guide explains how to configure Leaf to connect to Databricks as a clinical data source.

## Overview

Databricks support was added to Leaf to enable querying data stored in Databricks SQL Warehouses or compute clusters. The integration uses ODBC connectivity with support for multiple authentication methods.

## Prerequisites

1. **Databricks Workspace**: Access to a Databricks workspace with:
   - A SQL Warehouse (recommended) or compute cluster
   - Appropriate permissions to query your clinical data

2. **ODBC Driver**: Install the Databricks ODBC driver on the server running Leaf:
   - Download from: https://www.databricks.com/spark/odbc-drivers-download
   - Installation guide: https://docs.databricks.com/integrations/odbc/

3. **Authentication Credentials**: One of the following:
   - Personal Access Token (PAT) - Legacy method
   - OAuth 2.0 Token
   - OAuth M2M (Service Principal)

## Connection Configuration

### 1. Gather Connection Details

From your Databricks workspace:

**For SQL Warehouse:**
1. Navigate to **SQL > SQL Warehouses**
2. Click on your target warehouse
3. Go to **Connection Details** tab
4. Note the following:
   - Server hostname (e.g., `your-workspace.cloud.databricks.com`)
   - HTTP path (e.g., `/sql/1.0/warehouses/abc123xyz`)
   - Port: `443`

**For Compute Cluster:**
1. Navigate to **Compute**
2. Click on your cluster
3. Go to **Configuration > Advanced Options > JDBC/ODBC**
4. Note the same connection details as above

### 2. Create Authentication Credentials

#### Option A: Personal Access Token (Legacy - Simple but not recommended for production)

1. In Databricks workspace, go to **Settings > User Settings**
2. Click **Access Tokens** tab
3. Click **Generate New Token**
4. Set expiration and comment
5. Copy the token (shown only once!)

#### Option B: OAuth M2M (Recommended for production/service accounts)

1. Create a service principal:
   ```bash
   # Using Databricks CLI
   databricks service-principals create --display-name "leaf-service"
   ```

2. Create OAuth secret for the service principal
3. Grant permissions to your SQL Warehouse or cluster
4. Note the Client ID (Application ID) and Client Secret

### 3. Build Connection String

The connection string format depends on your authentication method:

#### Using Personal Access Token:
```
Driver={Simba Spark ODBC Driver};Host=your-workspace.cloud.databricks.com;Port=443;HTTPPath=/sql/1.0/warehouses/abc123xyz;SSL=1;ThriftTransport=2;AuthMech=3;UID=token;PWD=YOUR_PAT_TOKEN
```

#### Using OAuth M2M (Service Principal):
```
Driver={Simba Spark ODBC Driver};Host=your-workspace.cloud.databricks.com;Port=443;HTTPPath=/sql/1.0/warehouses/abc123xyz;SSL=1;ThriftTransport=2;AuthMech=11;Auth_Flow=1;Auth_Client_ID=YOUR_CLIENT_ID;Auth_Client_Secret=YOUR_SECRET;Auth_Scope=all-apis
```

**Connection String Parameters:**
- `Driver`: Path to ODBC driver (Windows: `{Simba Spark ODBC Driver}`, Linux: full path)
- `Host`: Your Databricks server hostname
- `Port`: Always `443`
- `HTTPPath`: Path to your warehouse or cluster
- `SSL`: Always `1` (enabled)
- `ThriftTransport`: Always `2`
- `AuthMech`: 
  - `3` for Personal Access Token
  - `11` for OAuth
- For PAT:
  - `UID`: Always `token`
  - `PWD`: Your personal access token
- For OAuth M2M:
  - `Auth_Flow`: `1` for M2M
  - `Auth_Client_ID`: Service principal UUID
  - `Auth_Client_Secret`: OAuth secret
  - `Auth_Scope`: `all-apis`

### 4. Configure Leaf

Update your `appsettings.json`:

```json
{
  "Db": {
    "App": {
      "Connection": "Server=your-app-db-server;Database=LeafDB;...",
      "DefaultTimeout": 60
    },
    "Clin": {
      "Connection": "Driver={Simba Spark ODBC Driver};Host=your-workspace.cloud.databricks.com;Port=443;HTTPPath=/sql/1.0/warehouses/abc123xyz;SSL=1;ThriftTransport=2;AuthMech=3;UID=token;PWD=YOUR_TOKEN",
      "DefaultTimeout": 180,
      "RDBMS": "DATABRICKS",
      "Cohort": {
        "QueryStrategy": "PARALLEL",
        "MaxParallelThreads": 5
      }
    }
  },
  "Compiler": {
    "Alias": "@",
    "FieldPersonId": "person_id",
    "FieldEncounterId": "visit_occurrence_id"
  }
}
```

**Important Configuration Notes:**

1. **RDBMS**: Must be set to `"DATABRICKS"`
2. **QueryStrategy**: Must be `"PARALLEL"` (CTE strategy is not supported with Databricks)
3. **Connection String**: Store sensitive tokens as environment variables:

```json
{
  "Db": {
    "Clin": {
      "Connection": "LEAF_DATABRICKS_CONNECTION"
    }
  }
}
```

Then set the environment variable:
```bash
export LEAF_DATABRICKS_CONNECTION="Driver={Simba Spark ODBC Driver};Host=...;PWD=dapi1234567890abcdef"
```

### 5. Configure Clinical Data Schema

Ensure your Databricks tables follow the expected schema conventions. Update the `Compiler` section in `appsettings.json` to match your table structure:

```json
{
  "Compiler": {
    "Alias": "@",
    "FieldPersonId": "person_id",      // Your person/patient ID column
    "FieldEncounterId": "visit_occurrence_id"  // Your encounter/visit ID column
  }
}
```

## Data Model Requirements

Your Databricks tables should follow these conventions:

1. **Person/Patient ID**: A unique identifier for each patient
2. **Encounter/Visit ID**: A unique identifier for each clinical encounter
3. **Data Types**: Databricks SQL dialect supports:
   - `STRING` for text and GUIDs
   - `INT` for integers
   - `DECIMAL(18,3)` for decimals
   - `TIMESTAMP` for dates/times
   - `BOOLEAN` for true/false values

## Performance Considerations

1. **SQL Warehouse vs Cluster**:
   - **SQL Warehouses** are recommended for production (auto-scaling, optimized for SQL)
   - Compute clusters work but may have cold start delays

2. **Partitioning**: Ensure your clinical tables are properly partitioned for optimal query performance

3. **Caching**: Databricks Delta Lake caching can significantly improve repeated query performance

4. **Query Timeout**: Default is 180 seconds. Adjust `DefaultTimeout` if needed for complex queries

5. **Parallel Threads**: Start with 5 `MaxParallelThreads` and adjust based on warehouse size and query complexity

## Security Best Practices

1. **Use Service Principals**: Prefer OAuth M2M over personal access tokens for production
2. **Token Rotation**: Implement a process to rotate access tokens regularly
3. **Environment Variables**: Never commit tokens to source control
4. **Least Privilege**: Grant only necessary permissions to the service principal
5. **Network Security**: Use private endpoints if connecting from within Azure/AWS/GCP

## Troubleshooting

### Connection Issues

**Error: "Cannot open connection"**
- Verify ODBC driver is installed: `odbcinst -q -d`
- Test connection string with `isql` (Linux) or ODBC Data Source Administrator (Windows)
- Check firewall rules allow outbound HTTPS to Databricks

**Error: "Authentication failed"**
- Verify token hasn't expired
- Check service principal has permissions on warehouse/cluster
- Ensure connection string format is correct

### Query Issues

**Error: "Query timeout"**
- Increase `DefaultTimeout` in configuration
- Check warehouse is running (not in stopped state)
- Optimize table partitioning and queries

**Error: "Invalid column"**
- Verify `FieldPersonId` and `FieldEncounterId` match your table schema
- Check case sensitivity (Databricks is case-insensitive by default)

### Performance Issues

- Monitor query execution in Databricks SQL Query History
- Consider increasing SQL Warehouse size
- Review and optimize complex concept SQL
- Check if tables need optimization: `OPTIMIZE table_name`

## Example Configuration Files

### Development Environment
```json
{
  "Db": {
    "Clin": {
      "Connection": "Driver={Simba Spark ODBC Driver};Host=dev-workspace.cloud.databricks.com;Port=443;HTTPPath=/sql/1.0/warehouses/dev123;SSL=1;ThriftTransport=2;AuthMech=3;UID=token;PWD=dapi_dev_token",
      "RDBMS": "DATABRICKS",
      "Cohort": {
        "QueryStrategy": "PARALLEL"
      }
    }
  }
}
```

### Production Environment (with environment variables)
```json
{
  "Db": {
    "Clin": {
      "Connection": "DATABRICKS_CONNECTION_STRING",
      "RDBMS": "DATABRICKS",
      "DefaultTimeout": 300,
      "Cohort": {
        "QueryStrategy": "PARALLEL",
        "MaxParallelThreads": 10
      }
    }
  }
}
```

```bash
# Set as environment variable
export DATABRICKS_CONNECTION_STRING="Driver={Simba Spark ODBC Driver};Host=prod-workspace.cloud.databricks.com;Port=443;HTTPPath=/sql/1.0/warehouses/prod456;SSL=1;ThriftTransport=2;AuthMech=11;Auth_Flow=1;Auth_Client_ID=abc-123-def;Auth_Client_Secret=your-secret;Auth_Scope=all-apis"
```

## Additional Resources

- [Databricks ODBC Driver Documentation](https://docs.databricks.com/integrations/odbc/)
- [Databricks Authentication Guide](https://docs.databricks.com/integrations/odbc/authentication.html)
- [Databricks SQL Warehouse Configuration](https://docs.databricks.com/compute/sql-warehouse/)
- [Leaf Documentation](https://github.com/uwrit/leaf)

## Support

For issues specific to:
- **Databricks connectivity**: Contact Databricks support or check their documentation
- **Leaf integration**: Open an issue on the Leaf GitHub repository
- **ODBC driver**: Check Simba/Databricks ODBC driver documentation
