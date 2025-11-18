# Databricks Support Implementation Summary

## Overview
This document summarizes the implementation of Databricks support for the Leaf research data platform. Databricks can now be used as a clinical database provider alongside existing support for SQL Server, MySQL, MariaDB, PostgreSQL, Oracle, and BigQuery.

## Changes Made

### 1. Model Layer Changes

**File: `src/server/Model/Options/ClinDbOptions.cs`**
- Added `DATABRICKS` constant for configuration
- Added `Databricks = 7` to `RdbmsType` enum
- Updated `ValidRdbms` array to include DATABRICKS
- Added case statement in `WithRdbms()` method to handle Databricks configuration

### 2. SQL Dialect Implementation

**File: `src/server/Services/Compiler/SqlBuilder/Dialect.cs`**
- Created new `DatabricksSqlDialect` class implementing `ISqlDialect`
- Implemented Databricks-specific SQL syntax:
  - `Now()`: Returns `CURRENT_TIMESTAMP()`
  - `Intersect()`: Returns `INTERSECT`
  - `Except()`: Returns `EXCEPT`
  - `DateAdd()`: Uses interval arithmetic (e.g., `date + INTERVAL 1 DAY`)
  - `ToSqlType()`: Maps to Databricks types (STRING, INT, DECIMAL, TIMESTAMP, BOOLEAN)
  - `ToSqlParamName()`: Uses `:paramName` format for parameters
  - `Convert()`: Uses `CAST(value AS type)` syntax

### 3. Query Executor Implementation

**File: `src/server/Services/Compiler/SqlProviderQueryExecutor.cs`**
- Created new `DatabricksQueryExecutor` class implementing `ISqlProviderQueryExecutor`
- Uses ADO.NET ODBC connectivity (`System.Data.Odbc`)
- Implements parameter binding with `:paramName` format
- Maps C# types to ODBC types (VarChar, Decimal, Int, DateTime, etc.)
- Follows the same pattern as PostgreSQL and other providers

### 4. Cached Cohort Preparer Implementation

**File: `src/server/Services/Cohort/CachedCohortPreparer.cs`**
- Created new `DatabricksCachedCohortPreparer` class
- Inherits from `BaseCachedCohortPreparer`
- Uses `CREATE TEMPORARY TABLE` for cohort staging
- Implements batched inserts (1000 records per batch)
- Uses `TRUE/FALSE` for boolean values (not 1/0)
- Implements cleanup with `DROP TABLE IF EXISTS`

### 5. Service Registration

**File: `src/server/API/Options/StartupExtensions.Services.cs`**
- Added service registration for Databricks in the DI container
- Registers three transient services:
  - `ISqlDialect` → `DatabricksSqlDialect`
  - `ISqlProviderQueryExecutor` → `DatabricksQueryExecutor`
  - `ICachedCohortPreparer` → `DatabricksCachedCohortPreparer`

### 6. Configuration Validation

**File: `src/server/API/Options/StartupExtensions.Options.cs`**
- Updated RDBMS validation logic
- Databricks added to list of systems that cannot use CTE query strategy
- Must use PARALLEL query strategy only

### 7. Documentation

**File: `docs/deploy/db/DATABRICKS.md`**
- Comprehensive guide for Databricks integration
- Connection string examples for different authentication methods
- Configuration examples
- Troubleshooting guide
- Security best practices

## Technical Architecture

### Connection Flow
```
Leaf Application
    ↓
DatabricksQueryExecutor (uses ODBC)
    ↓
System.Data.Odbc.OdbcConnection
    ↓
Databricks ODBC Driver
    ↓
Databricks SQL Warehouse / Cluster
    ↓
Clinical Data (Delta Lake tables)
```

### Query Execution Pattern
1. Leaf compiles query using `DatabricksSqlDialect`
2. Query is parameterized with `:paramName` format
3. `DatabricksQueryExecutor` creates ODBC connection
4. Parameters are bound as ODBC parameters
5. Query executes against Databricks
6. Results returned via `ILeafDbDataReader`

### Cohort Caching Strategy
1. Cohort IDs fetched from Leaf app database
2. Temporary table created in Databricks session
3. Cohort data inserted in batches (1000 records)
4. Main query joins with temporary cohort table
5. Temporary table dropped after query completion

## Configuration Requirements

### Minimum Configuration
```json
{
  "Db": {
    "Clin": {
      "Connection": "Driver={Simba Spark ODBC Driver};Host=your-workspace.cloud.databricks.com;Port=443;HTTPPath=/sql/1.0/warehouses/xxx;SSL=1;ThriftTransport=2;AuthMech=3;UID=token;PWD=YOUR_TOKEN",
      "RDBMS": "DATABRICKS",
      "Cohort": {
        "QueryStrategy": "PARALLEL"
      }
    }
  }
}
```

### Prerequisites
1. **Databricks ODBC Driver** must be installed on the Leaf server
2. **Connection Details** from Databricks workspace:
   - Server hostname
   - HTTP path to SQL warehouse or cluster
3. **Authentication** via one of:
   - Personal Access Token (PAT)
   - OAuth 2.0 tokens
   - OAuth M2M (Service Principal)

## Limitations and Constraints

1. **Query Strategy**: Only PARALLEL strategy is supported (not CTE)
   - Databricks doesn't support temporary tables in CTEs the same way as SQL Server
   - Parallel strategy creates temporary tables that persist for the session

2. **ODBC Driver Required**: Unlike BigQuery (which uses native API), Databricks requires ODBC driver installation

3. **Parameter Format**: Uses `:paramName` format (like PostgreSQL), not `@paramName` (like SQL Server)

4. **Temporary Table Scope**: Temporary tables are session-scoped in Databricks

## Testing Recommendations

1. **Connection Testing**:
   ```bash
   # Linux - test ODBC connection
   isql -v "Databricks" "token" "YOUR_TOKEN"
   ```

2. **Query Testing**:
   - Test simple SELECT queries first
   - Verify temporary table creation works
   - Test parameterized queries
   - Verify date functions work correctly

3. **Performance Testing**:
   - Test with varying cohort sizes
   - Monitor Databricks Query History
   - Adjust `MaxParallelThreads` as needed
   - Consider SQL Warehouse size/scaling

## Security Considerations

1. **Token Management**:
   - Store tokens as environment variables
   - Rotate tokens regularly
   - Use service principals for production

2. **Permissions**:
   - Grant minimum required permissions
   - Use workspace-level or catalog-level access controls
   - Monitor query execution and data access

3. **Network**:
   - Use private endpoints if possible
   - Ensure firewall allows HTTPS to Databricks
   - Consider VPN/VNet peering for on-premise Leaf deployments

## Future Enhancements

Potential improvements that could be made:

1. **Unity Catalog Support**: Explicitly handle catalog.schema.table naming
2. **Token Refresh**: Implement automatic token refresh for OAuth
3. **Connection Pooling**: Optimize ODBC connection pooling settings
4. **Query Optimization**: Add Databricks-specific query hints
5. **Delta Lake Features**: Leverage time travel, ZORDER, OPTIMIZE
6. **Photon Support**: Optimize queries for Photon engine

## Compatibility Matrix

| Component | Version | Notes |
|-----------|---------|-------|
| Databricks Runtime | 10.4+ | Recommended for SQL features |
| ODBC Driver | 2.6.26+ | Minimum version |
| .NET | Core 3.1+ | As per Leaf requirements |
| SQL Warehouse | Serverless/Pro/Classic | All supported |
| Compute Cluster | Standard/High-Concurrency | Both supported |

## Support and Resources

- **Databricks Documentation**: https://docs.databricks.com/integrations/odbc/
- **Leaf GitHub**: https://github.com/uwrit/leaf
- **ODBC Driver Download**: https://www.databricks.com/spark/odbc-drivers-download

## Contributors

Implementation by: GitHub Copilot (Claude Sonnet 4.5)
Date: November 2025
Version: Leaf 3.x+ compatible
