# Databricks Quick Start Guide for Leaf

## Installation Checklist

- [ ] Install Databricks ODBC driver on Leaf server
- [ ] Obtain Databricks workspace connection details
- [ ] Create authentication credentials (PAT or Service Principal)
- [ ] Update Leaf configuration
- [ ] Test connection
- [ ] Deploy and verify

## 1. Install ODBC Driver

### Windows
```powershell
# Download from https://www.databricks.com/spark/odbc-drivers-download
# Run installer: SimbaSparkODBC-x.x.x.xxxx.msi
```

### Linux (Ubuntu/Debian)
```bash
# Download .deb package
wget https://databricks-bi-artifacts.s3.us-east-2.amazonaws.com/simbaspark-drivers/odbc/x.x.x/SimbaSparkODBC-x.x.x.xxxx-Debian-64bit.zip

# Extract and install
unzip SimbaSparkODBC-x.x.x.xxxx-Debian-64bit.zip
sudo dpkg -i simbaspark_x.x.x.xxxx-2_amd64.deb

# Verify installation
odbcinst -q -d
```

### Linux (RHEL/CentOS)
```bash
# Download .rpm package
wget https://databricks-bi-artifacts.s3.us-east-2.amazonaws.com/simbaspark-drivers/odbc/x.x.x/SimbaSparkODBC-x.x.x.xxxx-RedHat-64bit.zip

# Extract and install
unzip SimbaSparkODBC-x.x.x.xxxx-RedHat-64bit.zip
sudo rpm -i simbaspark-x.x.x.xxxx-2.x86_64.rpm

# Verify installation
odbcinst -q -d
```

## 2. Get Connection Details

### From Databricks SQL Warehouse
1. Login to Databricks workspace
2. Click **SQL** → **SQL Warehouses**
3. Select your warehouse
4. Click **Connection Details** tab
5. Copy:
   - **Server hostname**: e.g., `adb-1234567890123456.7.azuredatabricks.net`
   - **HTTP path**: e.g., `/sql/1.0/warehouses/abc123def456`
   - **Port**: `443`

### From Databricks Cluster
1. Login to Databricks workspace
2. Click **Compute**
3. Select your cluster
4. Click **Configuration** → **Advanced Options** → **JDBC/ODBC**
5. Copy the same details as above

## 3. Create Authentication

### Option A: Personal Access Token (Quickest)
```bash
# In Databricks workspace
# Settings → User Settings → Access Tokens → Generate New Token
# Copy the token immediately (shown only once)
```

### Option B: Service Principal (Recommended for Production)
```bash
# Create service principal
databricks service-principals create --display-name "leaf-databricks"

# Create OAuth secret
databricks service-principals create-secret --service-principal-id <SP_ID>

# Grant warehouse permissions
# In Databricks UI: SQL Warehouses → Your Warehouse → Permissions
# Add service principal with "Can Use" permission
```

## 4. Configure Leaf

### Minimum appsettings.json
```json
{
  "Db": {
    "App": {
      "Connection": "Server=your-app-db;Database=LeafDB;Trusted_Connection=True;",
      "DefaultTimeout": 60
    },
    "Clin": {
      "Connection": "Driver={Simba Spark ODBC Driver};Host=YOUR_HOST;Port=443;HTTPPath=YOUR_PATH;SSL=1;ThriftTransport=2;AuthMech=3;UID=token;PWD=YOUR_TOKEN",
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

### Production (with Environment Variables)
```json
{
  "Db": {
    "Clin": {
      "Connection": "DATABRICKS_CONNECTION",
      "DefaultTimeout": 180,
      "RDBMS": "DATABRICKS",
      "Cohort": {
        "QueryStrategy": "PARALLEL",
        "MaxParallelThreads": 5
      }
    }
  }
}
```

```bash
# Set environment variable
export DATABRICKS_CONNECTION="Driver={Simba Spark ODBC Driver};Host=YOUR_HOST;Port=443;HTTPPath=YOUR_PATH;SSL=1;ThriftTransport=2;AuthMech=3;UID=token;PWD=YOUR_TOKEN"
```

## 5. Test Connection

### Test ODBC Connection (Linux)
```bash
# Create test DSN
cat > /tmp/databricks.ini << EOL
[Databricks]
Driver=Simba Spark ODBC Driver
Host=YOUR_HOST
Port=443
HTTPPath=YOUR_PATH
SSL=1
ThriftTransport=2
AuthMech=3
UID=token
PWD=YOUR_TOKEN
EOL

# Test connection
isql -v Databricks token YOUR_TOKEN

# Test query
echo "SELECT 1 as test;" | isql -v Databricks token YOUR_TOKEN
```

### Test from Application
```bash
# Build and run Leaf
cd src/server
dotnet build
dotnet run --project API

# Check logs for connection success
# Expected: "Clinical database configured: DATABRICKS"
```

## 6. Verify Data Access

### Create Test Concept
```sql
-- In Leaf admin panel, create a test concept
-- SQL Statement:
SELECT 
  person_id,
  visit_occurrence_id,
  1 as concept_count
FROM your_catalog.your_schema.person
LIMIT 100;
```

### Run Test Query
1. Login to Leaf UI
2. Navigate to **Visualize**
3. Drag your test concept to the panel
4. Click **Run Query**
5. Verify patient count appears

## Connection String Templates

### PAT Authentication
```
Driver={Simba Spark ODBC Driver};Host=<HOST>;Port=443;HTTPPath=<PATH>;SSL=1;ThriftTransport=2;AuthMech=3;UID=token;PWD=<TOKEN>
```

### OAuth M2M (Service Principal)
```
Driver={Simba Spark ODBC Driver};Host=<HOST>;Port=443;HTTPPath=<PATH>;SSL=1;ThriftTransport=2;AuthMech=11;Auth_Flow=1;Auth_Client_ID=<CLIENT_ID>;Auth_Client_Secret=<SECRET>;Auth_Scope=all-apis
```

### With Catalog/Schema Defaults (Optional)
```
Driver={Simba Spark ODBC Driver};Host=<HOST>;Port=443;HTTPPath=<PATH>;SSL=1;ThriftTransport=2;AuthMech=3;UID=token;PWD=<TOKEN>;Catalog=<CATALOG>;Schema=<SCHEMA>
```

## Replace These Values

| Placeholder | Example | Where to Find |
|------------|---------|---------------|
| `<HOST>` | `adb-123.7.azuredatabricks.net` | Databricks Connection Details |
| `<PATH>` | `/sql/1.0/warehouses/abc123` | Databricks Connection Details |
| `<TOKEN>` | `dapi1234567890abcdef` | Access Tokens page |
| `<CLIENT_ID>` | `abc-123-def-456` | Service Principal page |
| `<SECRET>` | `secret-value` | Service Principal OAuth secret |
| `<CATALOG>` | `main` | Unity Catalog |
| `<SCHEMA>` | `default` | Schema name |

## Common Issues & Quick Fixes

### "Cannot connect to database"
```bash
# Check ODBC driver installed
odbcinst -q -d | grep -i spark

# Test connection manually
isql -v "DSN_NAME" "token" "YOUR_TOKEN"
```

### "Authentication failed"
```bash
# Verify token hasn't expired
# Check token in Databricks: Settings → User Settings → Access Tokens

# Test token with curl
curl -H "Authorization: Bearer YOUR_TOKEN" \
  https://YOUR_HOST/api/2.0/warehouses
```

### "Query timeout"
```json
{
  "Db": {
    "Clin": {
      "DefaultTimeout": 300  // Increase from 180
    }
  }
}
```

### "Invalid column: person_id"
```json
{
  "Compiler": {
    "FieldPersonId": "patient_id",  // Match your column name
    "FieldEncounterId": "encounter_id"  // Match your column name
  }
}
```

## Performance Tuning

### Optimize Warehouse Size
- Small queries: Serverless or X-Small
- Medium queries: Small or Medium  
- Large cohort queries: Large or X-Large

### Adjust Parallel Threads
```json
{
  "Db": {
    "Clin": {
      "Cohort": {
        "MaxParallelThreads": 10  // Increase for larger warehouses
      }
    }
  }
}
```

### Enable Photon (if available)
- In Databricks: SQL Warehouses → Your Warehouse → Photon Enabled

## Next Steps

1. ✅ Connection working → Configure clinical concepts
2. ✅ Test queries passing → Set up user authentication
3. ✅ Basic cohorts working → Import clinical ontology
4. ✅ Production ready → Enable monitoring and logging

## Resources

- **Full Documentation**: `docs/deploy/db/DATABRICKS.md`
- **Implementation Details**: `DATABRICKS_IMPLEMENTATION.md`
- **Databricks ODBC Docs**: https://docs.databricks.com/integrations/odbc/
- **Leaf Documentation**: https://github.com/uwrit/leaf

## Support

- Databricks Issues: Check Databricks documentation or support
- Leaf Issues: Open issue on GitHub
- ODBC Issues: Check Simba ODBC driver documentation
