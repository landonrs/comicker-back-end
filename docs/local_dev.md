# Local Development Guide

This guide provides detailed instructions for setting up and running the Comicker Back End locally on your development machine.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Initial Setup](#initial-setup)
- [Database Setup](#database-setup)
- [Running the Application](#running-the-application)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Development Workflow](#development-workflow)

## Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.8 or higher**
  ```bash
  python --version  # Should show 3.8+
  ```

- **pip** (Python package manager)
  ```bash
  pip --version
  ```

- **Docker** (for PostgreSQL)
  ```bash
  docker --version
  docker-compose --version
  ```

- **AWS SAM CLI** (for running Lambda functions locally)
  ```bash
  sam --version
  ```

  If not installed, follow the [AWS SAM CLI installation guide](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-sam-cli-install.html).

- **psql** (optional, for database management)
  ```bash
  psql --version
  ```

## Initial Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd comicker-back-end
```

### 2. Create a Virtual Environment (Recommended)

Using a virtual environment isolates project dependencies:

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

You should see `(venv)` in your terminal prompt when activated.

### 3. Install Python Dependencies

Install the shared common layer dependencies:

```bash
pip install -r common/requirements.txt
```

This installs:
- `requests` - HTTP library
- `aws-psycopg2` - PostgreSQL adapter for Python (AWS Lambda compatible)

For local development, you may also want to install development tools:

```bash
# Optional: install testing and development tools
pip install pytest pytest-cov boto3 moto
```

### 4. Set Environment Variables

The application uses environment variables for configuration. Create a `.env` file in the project root (this file is gitignored):

```bash
# .env file for local development
SYSTEM=local
PYTHONWARNINGS=ignore
```

**Important:** For local development, database credentials are hardcoded in `common/comic_table.py`:
- **Database:** `comicker`
- **User:** `docker`
- **Password:** `docker`
- **Host:** `localhost`
- **Port:** `5432`

**Warning:** Never commit real production credentials to version control. Production uses AWS Systems Manager Parameter Store for secrets.

## Database Setup

### 1. Start PostgreSQL with Docker Compose

The project includes a Docker Compose configuration for local PostgreSQL:

```bash
# Start PostgreSQL container in detached mode
docker-compose -f postgres-local/docker-compose.yml up -d
```

This command:
- Downloads the PostgreSQL Docker image (if not already present)
- Creates a container named `pg-docker`
- Exposes PostgreSQL on `localhost:5432`
- Automatically runs `postgres-local/schema.sql` on first start
- Sets up the `comicker` database with the `comic` table

### 2. Verify PostgreSQL is Running

Check that the container is running:

```bash
docker ps
```

You should see output like:
```
CONTAINER ID   IMAGE      COMMAND                  STATUS         PORTS                    NAMES
abc123def456   postgres   "docker-entrypoint.s…"   Up 2 minutes   0.0.0.0:5432->5432/tcp   pg-docker
```

View container logs:

```bash
docker logs pg-docker
```

Look for messages indicating the database was created and schema was applied.

### 3. Connect to the Database (Optional)

You can connect to the database using `psql` or a GUI tool:

#### Using psql

```bash
psql -h localhost -U docker -d comicker
```

When prompted, enter password: `docker`

#### Using a GUI Tool

Configure your database client with:
- **Host:** `localhost`
- **Port:** `5432`
- **Database:** `comicker`
- **Username:** `docker`
- **Password:** `docker`

Popular GUI options:
- [pgAdmin](https://www.pgadmin.org/)
- [DBeaver](https://dbeaver.io/)
- [TablePlus](https://tableplus.com/)

### 4. Verify Schema

Once connected, verify the `comic` table exists:

```sql
-- List all tables
\dt

-- Describe comic table structure
\d comic

-- View table contents
SELECT * FROM comic;
```

Expected table structure:
```
                     Table "public.comic"
    Column    |           Type           | Nullable | Default
--------------+--------------------------+----------+---------
 comicId      | character varying        | not null |
 title        | character varying        |          |
 panels       | jsonb                    |          |
 createDate   | timestamp with time zone | not null |
 lastUpdated  | timestamp with time zone | not null | now()
```

### 5. Manual Schema Initialization (If Needed)

If the schema wasn't automatically applied, you can apply it manually:

```bash
# Using psql
psql -h localhost -U docker -d comicker -f postgres-local/schema.sql

# Or connect first, then run:
psql -h localhost -U docker -d comicker
\i postgres-local/schema.sql
```

Alternatively, use Python to initialize:

```python
# Create a test script or uncomment lines in common/comic_table.py
from common.comic_table import ComicTable

# Initialize connection (will create tables if they don't exist)
table = ComicTable()
```

### 6. Seed Test Data (Optional)

To test with sample data, create a seed script:

```python
# seed_data.py
import os
import json
os.environ['SYSTEM'] = 'local'

from common.comic_table import ComicTable

table = ComicTable()

# Create sample comics
sample_comics = [
    {
        "comicId": "test-001",
        "title": "My First Test Comic",
        "panels": [
            {"panelId": "p1", "imageUrl": "http://example.com/1.png", "votes": 5},
            {"panelId": "p2", "imageUrl": "http://example.com/2.png", "votes": 3}
        ]
    },
    {
        "comicId": "test-002",
        "title": "Another Test Comic",
        "panels": [
            {"panelId": "p1", "imageUrl": "http://example.com/3.png", "votes": 10}
        ]
    }
]

for comic in sample_comics:
    try:
        table.create_comic(comic)
        print(f"Created comic: {comic['comicId']}")
    except Exception as e:
        print(f"Error creating comic {comic['comicId']}: {e}")
```

Run the seed script:

```bash
python seed_data.py
```

## Running the Application

### 1. Build the SAM Application

Before running locally, build the SAM application:

```bash
sam build
```

This command:
- Packages each Lambda function
- Includes dependencies from `requirements.txt` files
- Builds the shared Lambda layer (`ComickerCommon`)
- Creates artifacts in `.aws-sam/build/`

Expected output:
```
Building function 'GetAllComicsFunction'
Building function 'GetComicFunction'
Building function 'CreateComicFunction'
Building function 'voteOnComicFunction'
Building layer 'ComickerCommon'

Build Succeeded
```

### 2. Start the Local API

Run the API locally using SAM:

```bash
sam local start-api --template template.yaml
```

**Important:** This command requires Docker to be running, as SAM uses Docker containers to simulate Lambda execution.

You should see output like:
```
Mounting GetAllComicsFunction at http://127.0.0.1:3000/comics/{pageId} [GET]
Mounting GetComicFunction at http://127.0.0.1:3000/comics/comic/{comicId} [GET]
Mounting CreateComicFunction at http://127.0.0.1:3000/comics/comic/create [POST]
Mounting voteOnComicFunction at http://127.0.0.1:3000/comics/comic/{comicId}/vote [PUT]
```

The API is now running at `http://127.0.0.1:3000`.

### 3. Test Endpoints

Open a new terminal and test the endpoints:

```bash
# List comics (page 0)
curl http://127.0.0.1:3000/comics/0

# Get a specific comic (replace with actual ID)
curl http://127.0.0.1:3000/comics/comic/test-001

# Create a new comic
curl -X POST http://127.0.0.1:3000/comics/comic/create \
  -H "Content-Type: application/json" \
  -d '{
    "comicId": "local-test-123",
    "title": "Local Test Comic",
    "panels": [
      {
        "panelId": "panel1",
        "imageUrl": "https://example.com/image.png",
        "votes": 0
      }
    ]
  }'

# Vote on a comic
curl -X PUT http://127.0.0.1:3000/comics/comic/test-001/vote \
  -H "Content-Type: application/json" \
  -d '{
    "panels": [
      {
        "panelId": "p1",
        "imageUrl": "http://example.com/1.png",
        "votes": 6
      }
    ]
  }'
```

### 4. Invoke Individual Functions

You can also invoke Lambda functions directly (without API Gateway):

```bash
# Create a test event file
cat > test-event.json << 'EOF'
{
  "pathParameters": {
    "comicId": "test-001"
  }
}
EOF

# Invoke the function
sam local invoke GetComicFunction --event test-event.json
```

### 5. Hot Reloading (Development Mode)

For faster iteration, SAM supports hot reloading with the `--warm-containers` flag:

```bash
sam local start-api --warm-containers EAGER
```

This keeps containers running between requests, reducing cold start times during development.

## Testing

### Running Unit Tests

Each Lambda function has a `tests/` directory. To run tests:

```bash
# Run all tests (if pytest is configured at root)
pytest

# Run tests for a specific Lambda
cd lambdas/create-comic
python -m pytest tests/ -v

# Run with coverage
python -m pytest tests/ --cov=. --cov-report=html
```

### Manual Integration Testing

1. **Start the database and API:**
   ```bash
   docker-compose -f postgres-local/docker-compose.yml up -d
   sam local start-api
   ```

2. **Create a test comic:**
   ```bash
   curl -X POST http://127.0.0.1:3000/comics/comic/create \
     -H "Content-Type: application/json" \
     -d '{"comicId":"integration-test","title":"Test","panels":[]}'
   ```

3. **Verify it was created:**
   ```bash
   curl http://127.0.0.1:3000/comics/comic/integration-test
   ```

4. **Check database directly:**
   ```bash
   psql -h localhost -U docker -d comicker \
     -c "SELECT * FROM comic WHERE \"comicId\" = 'integration-test';"
   ```

### Automated Testing with Scripts

Create a test script:

```bash
#!/bin/bash
# test-api.sh

BASE_URL="http://127.0.0.1:3000"
COMIC_ID="test-$(date +%s)"

echo "Creating comic: $COMIC_ID"
curl -X POST "$BASE_URL/comics/comic/create" \
  -H "Content-Type: application/json" \
  -d "{\"comicId\":\"$COMIC_ID\",\"title\":\"Test\",\"panels\":[]}"

echo "\nRetrieving comic: $COMIC_ID"
curl "$BASE_URL/comics/comic/$COMIC_ID"

echo "\nListing comics"
curl "$BASE_URL/comics/0"
```

Make it executable and run:

```bash
chmod +x test-api.sh
./test-api.sh
```

## Troubleshooting

### Database Connection Errors

**Problem:** `unable to connect to the database`

**Solutions:**
1. Check if PostgreSQL container is running:
   ```bash
   docker ps | grep pg-docker
   ```

2. Restart the container:
   ```bash
   docker-compose -f postgres-local/docker-compose.yml restart
   ```

3. Check container logs:
   ```bash
   docker logs pg-docker
   ```

4. Verify port 5432 is not in use by another process:
   ```bash
   lsof -i :5432  # macOS/Linux
   netstat -ano | findstr :5432  # Windows
   ```

5. Test connection manually:
   ```bash
   psql -h localhost -U docker -d comicker
   ```

### SAM Build Errors

**Problem:** `Build Failed`

**Solutions:**
1. Ensure Docker is running:
   ```bash
   docker ps
   ```

2. Clean build artifacts and rebuild:
   ```bash
   rm -rf .aws-sam
   sam build
   ```

3. Check Python version matches Lambda runtime:
   ```bash
   python --version  # Should be 3.8+
   ```

4. Verify all requirements.txt files are valid:
   ```bash
   pip install -r common/requirements.txt
   ```

### SAM Local Start-API Errors

**Problem:** `Error: Unable to start the Local HTTP Server`

**Solutions:**
1. Check if port 3000 is already in use:
   ```bash
   lsof -i :3000  # macOS/Linux
   netstat -ano | findstr :3000  # Windows
   ```

2. Use a different port:
   ```bash
   sam local start-api --port 8080
   ```

3. Ensure template.yaml is valid:
   ```bash
   sam validate
   ```

### Lambda Timeout Errors

**Problem:** Function times out before completing

**Solutions:**
1. Increase timeout in template.yaml (Globals section):
   ```yaml
   Globals:
     Function:
       Timeout: 30  # Increase from 10 to 30 seconds
   ```

2. Rebuild and restart:
   ```bash
   sam build
   sam local start-api
   ```

### Import Errors in Lambda Functions

**Problem:** `ModuleNotFoundError: No module named 'comic_table'`

**Solutions:**
1. Ensure the Lambda layer is built:
   ```bash
   sam build ComickerCommon
   ```

2. Check that functions reference the layer in template.yaml:
   ```yaml
   Layers:
     - !Ref ComickerCommon
   ```

3. Verify common/requirements.txt exists and is not empty

### Database Schema Not Applied

**Problem:** `relation "comic" does not exist`

**Solutions:**
1. Check if schema.sql is mounted in docker-compose.yml:
   ```bash
   cat postgres-local/docker-compose.yml | grep schema.sql
   ```

2. Manually apply schema:
   ```bash
   psql -h localhost -U docker -d comicker -f postgres-local/schema.sql
   ```

3. Recreate the database container:
   ```bash
   docker-compose -f postgres-local/docker-compose.yml down -v
   docker-compose -f postgres-local/docker-compose.yml up -d
   ```

## Development Workflow

### Typical Development Cycle

1. **Start services:**
   ```bash
   docker-compose -f postgres-local/docker-compose.yml up -d
   sam local start-api --warm-containers EAGER
   ```

2. **Make code changes** in your editor

3. **Test changes:**
   - SAM automatically detects changes (with warm containers)
   - Test endpoint with curl or browser
   - Check logs in SAM terminal

4. **Run tests:**
   ```bash
   pytest lambdas/your-lambda/tests/
   ```

5. **Commit changes:**
   ```bash
   git add .
   git commit -m "Description of changes"
   ```

### Adding a New Lambda Function

1. **Create function directory:**
   ```bash
   mkdir -p lambdas/new-function
   cd lambdas/new-function
   ```

2. **Create handler file:**
   ```python
   # new_function.py
   import json
   from comic_table import ComicTable

   def new_function_handler(event, context):
       # Your logic here
       return {
           'statusCode': 200,
           'body': json.dumps({'message': 'Success'})
       }
   ```

3. **Create requirements.txt** (if needed):
   ```bash
   echo "requests" > requirements.txt
   ```

4. **Add to template.yaml:**
   ```yaml
   NewFunction:
     Type: AWS::Serverless::Function
     Properties:
       CodeUri: lambdas/new-function/
       Handler: new_function.new_function_handler
       Runtime: python3.8
       Environment:
         Variables:
           SYSTEM: !Ref System
       Events:
         Api:
           Type: HttpApi
           Properties:
             Path: /new-endpoint
             Method: get
       Role: arn:aws:iam::171911271663:role/comicker-backend-lambda-role
       Layers:
         - !Ref ComickerCommon
   ```

5. **Build and test:**
   ```bash
   sam build
   sam local start-api
   curl http://127.0.0.1:3000/new-endpoint
   ```

### Debugging

#### Print Debugging

Add print statements to your Lambda functions:

```python
def handler(event, context):
    print(f"Event: {json.dumps(event)}")
    print(f"Context: {context}")
    # Your code
```

Logs appear in the SAM terminal.

#### Using Python Debugger

You can use `pdb` for debugging:

```python
import pdb

def handler(event, context):
    pdb.set_trace()  # Breakpoint
    # Your code
```

Then invoke the function:
```bash
sam local invoke FunctionName --event event.json
```

#### Remote Debugging with VS Code

Configure `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "SAM Local",
      "type": "python",
      "request": "attach",
      "port": 5678,
      "host": "localhost",
      "pathMappings": [
        {
          "localRoot": "${workspaceFolder}",
          "remoteRoot": "/var/task"
        }
      ]
    }
  ]
}
```

Add `debugpy` to your function and start SAM with debug port exposed.

### Stopping Services

When finished developing:

```bash
# Stop SAM (Ctrl+C in terminal)

# Stop PostgreSQL
docker-compose -f postgres-local/docker-compose.yml stop

# Or stop and remove volumes (clears database)
docker-compose -f postgres-local/docker-compose.yml down -v
```

## Next Steps

- Review the [API documentation](api.md) for endpoint details
- Check [deployment documentation](deployment.md) for production deployment
- Explore the codebase in `lambdas/` and `common/`
- Write tests for your changes before committing
