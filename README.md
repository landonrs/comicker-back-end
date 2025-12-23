# Comicker Back End

A Python-based REST API for a collaborative comic voting application, built as serverless AWS Lambda functions with PostgreSQL backend. This project enables users to create, view, and vote on comic panels in a dynamic, community-driven comic creation platform.

## Key Features

- **RESTful API** - Clean HTTP endpoints for comic operations
- **Serverless Architecture** - AWS Lambda functions triggered via API Gateway
- **PostgreSQL Database** - Persistent storage for comics and voting data
- **Pagination Support** - Efficient comic browsing with page-based retrieval
- **JSONB Panel Storage** - Flexible storage for comic panel data
- **SAM Deployment** - Infrastructure as code using AWS SAM/CloudFormation
- **Local Development** - Docker-based PostgreSQL for local testing

## Architecture

The application is built using AWS serverless technologies:

- **API Gateway (HTTP API)** - Routes incoming HTTP requests to Lambda functions
- **AWS Lambda** - Serverless compute running Python 3.8 functions
- **PostgreSQL (RDS)** - Managed database for production; Docker for local development
- **Lambda Layers** - Shared dependencies (common code and AWS SDK)
- **SAM/CloudFormation** - Infrastructure defined in `template.yaml`

The `template.yaml` file defines four Lambda functions:
- `GetAllComicsFunction` - Lists comics with pagination
- `GetComicFunction` - Retrieves a single comic by ID
- `CreateComicFunction` - Creates new comics
- `voteOnComicFunction` - Updates voting on comic panels

## Prerequisites

- **Python 3.8+** - Runtime for Lambda functions
- **pip** - Python package installer
- **Docker** - For running PostgreSQL locally
- **AWS CLI** - For AWS service interaction
- **AWS SAM CLI** - For local testing and deployment
- **psql** (optional) - For manual database operations
- **virtualenv** (optional) - For isolated Python environments

## Quickstart

Get up and running in three steps:

```bash
# 1. Start PostgreSQL locally
docker-compose -f postgres-local/docker-compose.yml up -d

# 2. Install dependencies
pip install -r common/requirements.txt

# 3. Run API locally with SAM
sam local start-api --template template.yaml
```

The API will be available at `http://127.0.0.1:3000`. The database schema is automatically initialized on first start via `postgres-local/schema.sql`.

## Environment Variables

The application uses the following environment variables:

| Variable | Description | Example Value |
|----------|-------------|---------------|
| `SYSTEM` | Environment identifier (local/prod) | `local` or `prod` |
| `PYTHONWARNINGS` | Python warning behavior | `ignore` |
| `DB_HOST` | PostgreSQL host | `localhost` (local) |
| `DB_NAME` | Database name | `comicker` |
| `DB_USER` | Database user | `docker` (local) |
| `DB_PASSWORD` | Database password | `docker` (local) |

**Note:** The application automatically handles environment detection. Local mode uses hardcoded Docker credentials; production retrieves credentials from AWS Systems Manager Parameter Store (`comicker-db-creds`).

**Warning:** Never commit real credentials to version control. Production secrets are managed via AWS SSM.

## Local Development

For detailed local development instructions, see [docs/local_dev.md](docs/local_dev.md).

### Quick Local Setup

1. **Start PostgreSQL container:**
   ```bash
   docker-compose -f postgres-local/docker-compose.yml up -d
   ```

2. **Verify database is running:**
   ```bash
   docker ps  # Should show pg-docker container
   ```

3. **Install Python dependencies:**
   ```bash
   pip install -r common/requirements.txt
   ```

4. **Start local API server:**
   ```bash
   sam local start-api --template template.yaml
   ```

5. **Test endpoints:**
   ```bash
   # List comics (page 0)
   curl http://127.0.0.1:3000/comics/0

   # Get specific comic
   curl http://127.0.0.1:3000/comics/comic/{comicId}
   ```

### SAM Local Testing

SAM CLI can invoke Lambda functions locally:

```bash
# Start API Gateway locally
sam local start-api

# Invoke a specific function
sam local invoke GetComicFunction -e test-events/get-comic-event.json
```

## Database

### Connection Details

Database connection logic is in `common/comic_table.py`:
- **Local:** Connects to `localhost:5432` with user `docker/docker`
- **Production:** Connects to RDS endpoint with credentials from AWS SSM

### Schema Initialization

The database schema is defined in `postgres-local/schema.sql` and includes:
- `comic` table with columns: `comicId`, `title`, `panels` (JSONB), `createDate`, `lastUpdated`

The schema is automatically applied when the Docker container starts via the `docker-entrypoint-initdb.d` mount.

### Manual Schema Application

If needed, apply the schema manually:

```bash
# Connect to local database
psql -h localhost -U docker -d comicker

# Run schema file
\i postgres-local/schema.sql
```

Or use Python to initialize:

```python
# Uncomment and run the main section in common/comic_table.py
python -c "from common.comic_table import ComicTable; ComicTable()"
```

## API Endpoints

The API provides the following endpoints (see [docs/api.md](docs/api.md) for detailed examples):

| Method | Path | Description |
|--------|------|-------------|
| GET | `/comics/{pageId}` | List comics with pagination |
| GET | `/comics/comic/{comicId}` | Get a specific comic by ID |
| POST | `/comics/comic/create` | Create a new comic |
| PUT | `/comics/comic/{comicId}/vote` | Vote on comic panels |

### Quick Examples

```bash
# Get first page of comics
curl http://127.0.0.1:3000/comics/0

# Get comic by ID (replace with actual comic ID)
curl http://127.0.0.1:3000/comics/comic/abc123
```

**Note:** See [docs/api.md](docs/api.md) for complete request/response examples and payload formats.

## Testing

### Unit Tests

Tests are located in `lambdas/*/tests/` directories:

```bash
# Run all tests (if test runner is configured)
python -m pytest

# Run specific lambda tests
cd lambdas/create-comic
python -m pytest tests/
```

### Manual Testing

Use curl or Postman to test endpoints against the local SAM server:

```bash
# Create a test comic
curl -X POST http://127.0.0.1:3000/comics/comic/create \
  -H "Content-Type: application/json" \
  -d '{"comicId":"test123","title":"Test Comic","panels":[{"panel":1,"votes":0}]}'

# Retrieve it
curl http://127.0.0.1:3000/comics/comic/test123
```

## Deployment

For complete deployment instructions, see [docs/deployment.md](docs/deployment.md).

### Quick Deploy

The project uses AWS SAM for deployment:

```bash
# Build the SAM application
sam build

# Deploy to AWS (guided first time)
sam deploy --guided

# Subsequent deploys
sam deploy
```

The `template.yaml` defines all infrastructure including:
- API Gateway HTTP API
- Lambda functions with appropriate IAM roles
- Lambda layers for shared dependencies

**Prerequisites:**
- AWS CLI configured with appropriate credentials
- IAM role: `arn:aws:iam::171911271663:role/comicker-backend-lambda-role`
- S3 bucket for deployment artifacts
- RDS PostgreSQL instance for production
- SSM parameter `/comicker-db-creds` with production database credentials

## Troubleshooting

### Cannot Connect to Local Database

```bash
# Check if container is running
docker ps

# View container logs
docker logs pg-docker

# Restart container
docker-compose -f postgres-local/docker-compose.yml restart
```

### SAM Local Errors

```bash
# Rebuild SAM application
sam build

# Check Docker is running (SAM requires Docker)
docker --version

# Use --debug for verbose output
sam local start-api --debug
```

### Lambda Timeout Issues

The default Lambda timeout is 10 seconds (configured in `template.yaml` Globals). Increase if needed for complex operations.

### Database Connection in Production

Ensure:
1. Lambda has VPC access to RDS (if applicable)
2. RDS security group allows Lambda access
3. SSM parameter `comicker-db-creds` exists and is accessible
4. Lambda IAM role has `ssm:GetParameter` permission

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Create a feature branch from `master`
2. Make your changes with clear, descriptive commits
3. Test locally using Docker and SAM
4. Submit a pull request with a description of changes

### TODO Items

- [ ] Verify exact API endpoint paths and update documentation
- [ ] Confirm authentication/authorization requirements
- [ ] Add API request/response examples with real data
- [ ] Document error response formats
- [ ] Add integration tests
- [ ] Set up CI/CD pipeline

## Maintainers

This project is maintained by the Comicker development team.

For issues or questions, please open a GitHub issue or refer to the documentation in the `docs/` directory.

## License

[Add license information here]
