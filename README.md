# Setup

## Directory Setup

### Create directory for assignment 14

```bash
mkdir a14

cd a14/
```

### Clone module 14 github 

```bash
git clone git@github.com:kaw393939/module14_is601.git
```

## Initialization

### Delete current .git config file

```bash
rm -rf .git
```

### Open in vscode

```bash
code .
```

### Change python version to 3.11.15

```bash
pyenv local 3.11.15

#Check version
python3 --version
```   

**Add .python-version to .gitignore file**

### Create and activate virtual environment

```bash
python -m venv venv

source venv/bin/activate
```

### Initialize git repo and remote set to github

```bash
git init

git remote add origin git@github.com:dbalicky/FAIS601_m14.git
# Check with git remote-v
```

### Initial commit and push

```bash
git add .

git commit -m 'Initial commit'

git push -u origin main
```

# Establish Working CI Pipeline

## Update versions in test.yml

### Set Ubuntu version

Set to following version for test, security, and deploy workflows.

```yml
runs-on: ubuntu-24.04
```

### Set Postgres version

```yml
image: postgres:17
```

### Set Python version

```yml
python-version: '3.11.15'
```

## Install and Verify Dependencies

### Install project dependencies

```bash
# Update pip
python3 -m pip install --upgrade pip

pip install -r requirements.txt
```

### Verify dependency compatibility 

```bash
pip check
```
### Commit and push workflow changes

```bash
git add .

git commit -m 'updated workflow configuration'

git push
```

## Resolve aioredis Error

The following errors were reported in the Test workflow run after the latest push:

```txt
>   class TimeoutError(asyncio.TimeoutError, builtins.TimeoutError, RedisError):
E   TypeError: duplicate base class TimeoutError
```

### Replace aioredis with redis

**In requirements.txt:**

```bash
# replace aioredis==2.0.1 with:
redis==8.2.0
```

```bash
pip uninstall aioredis

pip install -r requirements.txt

pip check
```

### Update import in app/auth/redis.py

```py
import redis.asyncio as aioredis
```

### Commit and push changes

```bash
git add .

git commit -m 'replaced aioredis with redis 8.2.0 for workflow compatibility'

git push
```

# Verify Working Security and Vulnerability Workflow

## Fix Docker Image Build Failure

### Update Python version in Dockerfile

```dockerfile
FROM python:3.11-slim
```

### Commit and push changes

```bash
git add .

git commit -m 'updated python version in Dockerfile to 3.11-slim'

git push
```

## Update Vulnerable Dependencies

### Update following versions in requirements.txt

```txt
anyio==4.14.2
certifi==2026.10.18
cffi==2.0.0
cryptography==50.0.0
dnspython==2.9.2
fastapi==0.165.0
h11==0.16.0
httpcore==1.0.9
pyasn1==0.6.5
python-jose==3.5.0
python-multipart==0.0.30
starlette>=1.3.1
urllib3==2.8.0
```

### Update setuptools version install in Dockerfile

```dockerfile
RUN python -m pip install --no-cache-dir --upgrade pip "setuptools>=78.1.1" wheel
```

### Remove pip from runtime Docker image

This step is required due to Trivy scanner incorrectly detecting outdated setuptools version.

**Update in Dockerfile:**

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt && \
    python -m pip check && \
    python -m pip uninstall -y pip
```

### Verify dependency compatibility

```bash
pip install --dry-run -r requirements.txt

pip install -r requirements.txt

pip check
```

**Output:**
```txt
No broken requirements found.
```

### Commit and push changes

```bash
git add .

git commit -m 'updated dockerfile, verified dependency compatibility, and resolved trivy security vulnerabilities'

git push
```

# Docker Deployment

## Docker Hub Repository Configuration

### Create Docker repository

Create dbal7/fais601_m14 repo in Docker hub.

Create personal access tokens in docker and add to secrets in Github.

### Update Docker tags in test.yml

```yml
tags: |
    dbal7/fais601_m14:latest
    dbal7/fais601_m14:${{ github.sha }}
platforms: linux/amd64,linux/arm64
cache-from: type=registry,ref=dbal7/fais601_m14:cache
cache-to: type=inline,mode=max
```

## Build and Deploy Docker Image

### Build and test containers

```bash
docker compose up --build -d
```

### Check running containers

```bash
docker compose ps
```

### Verify image successfully created

```bash
docker images
```

### Tag local Docker image to Docker hub repository

```bash
docker tag a14-web:latest dbal7/fais601_m14:latest
```

### Push tagged image to docker

```bash
docker push dbal7/fais601_m14:latest
```

## Test and Push Changes

### Perform pytest

```bash
pytest
```

**Output:**

```bash
99 passed, 1 skipped in 6.15s
```

### Commit and pushed changes

```bash
git add .

git commit -m 'configured Docker repo; built, tested and tagged image to Docker hub'

git push
```

# Addressing Docker Deployment Issues

## Fix Internal Server Errors

Internal server errors when accessing localhost:8000.

### Inspect Docker container logs

```bash
docker compose logs --tail=100 web
```
Issue traces to TemplateResponse return statement in main.py

```bash
web-1  |     File "/app/app/main.py", line 96, in read_index
web-1  |     return templates.TemplateResponse("index.html", {"request": request})
```

### Update TemplateResponse syntax in app/main.py

**Replace the following lines:**

```py
return templates.TemplateResponse("index.html", {"request": request})
...
return templates.TemplateResponse("login.html", {"request": request})
...
return templates.TemplateResponse("register.html", {"request": request})
...
return templates.TemplateResponse("dashboard.html", {"request": request})
...
return templates.TemplateResponse("view_calculation.html", {"request": request, "calc_id": calc_id})
...
return templates.TemplateResponse("edit_calculation.html", {"request": request, "calc_id": calc_id})

```

**With:**

```py
return templates.TemplateResponse(request=request, name="index.html")
...
return templates.TemplateResponse(request=request, name="login.html")
...
return templates.TemplateResponse(request=request, name="register.html")
...
return templates.TemplateResponse(request=request, name="dashboard.html")
...
return templates.TemplateResponse(request=request, name="view_calculation.html", context={"calc_id": calc_id})
...
return templates.TemplateResponse(request=request, name="edit_calculation.html", context={"calc_id": calc_id})
```

### Rebuild Docker container and verify status

```bash
docker compose up --build -d

docker compose ps
```

**Verify that index, login, register, and dashboard pages on localhost:8000 load without error**

### Push tagged Docker image to Docker hub

```bash
docker push dbal7/fais601_m14:latest
```

### Commit and push changes

```bash
git add .

git commit -m 'fixed template response parameters in main.py that led to internal server errors with localhost:8000'

git push
```

# Implement Playwright Testing

### Create test_auth_ui.py file in tests/e2e

**Added following code to test_auth_ui.py:**

```py
from uuid import uuid4
from playwright.sync_api import expect


def create_user_data():
    unique_id = uuid4().hex[:8]

    return {
        "username": f"test_{unique_id}",
        "email": f"test_{unique_id}@example.com",
        "first_name": "Test",
        "last_name": "User",
        "password": "SecurePass123!"
    }


def register_user(page, fastapi_server, user):
    page.goto(f"{fastapi_server.rstrip('/')}/register")

    page.fill("#username", user["username"])
    page.fill("#email", user["email"])
    page.fill("#first_name", user["first_name"])
    page.fill("#last_name", user["last_name"])
    page.fill("#password", user["password"])
    page.fill("#confirm_password", user["password"])

    page.click("button[type='submit']")


# Positive registration test
def test_valid_registration(page, fastapi_server):
    user = create_user_data()

    register_user(page, fastapi_server, user)

    expect(page.locator("#successMessage")).to_contain_text(
        "Registration successful"
    )

    page.wait_for_url("**/login")


# Positive login test
def test_valid_login(page, fastapi_server):
    user = create_user_data()

    register_user(page, fastapi_server, user)
    page.wait_for_url("**/login")

    page.fill("#username", user["username"])
    page.fill("#password", user["password"])
    page.click("button[type='submit']")

    page.wait_for_url("**/dashboard")

    token = page.evaluate(
        "localStorage.getItem('access_token')"
    )

    assert token
    assert token.count(".") == 2


# Negative registration test
def test_invalid_registration(page, fastapi_server):
    user = create_user_data()
    user["password"] = "abc"

    register_user(page, fastapi_server, user)

    expect(page.locator("#errorMessage")).to_contain_text(
        "Password must be at least 8 characters"
    )


# Negative login test
def test_invalid_login(page, fastapi_server):
    user = create_user_data()

    register_user(page, fastapi_server, user)
    page.wait_for_url("**/login")

    page.fill("#username", user["username"])
    page.fill("#password", "WrongPassword123!")

    with page.expect_response(
        lambda response: response.url.endswith("/auth/login")
        and response.request.method == "POST"
    ) as response_info:
        page.click("button[type='submit']")

    assert response_info.value.status == 401

    expect(page.locator("#errorMessage")).to_contain_text(
        "Invalid username or password"
    )
```

### Install chromium and run tests

```bash
export PLAYWRIGHT_HOST_PLATFORM_OVERRIDE=ubuntu24.04-x64

python -m playwright install chromium

pytest tests/e2e/test_auth_ui.py -v --no-cov
```

**Pytest output:**

```bash
4 passed in 11.91s
```

### Rebuild container and push updated image to Docker hub

```bash
docker compose up --build -d

docker push dbal7/fais601_m14:latest
```

### Commit and push changes

```bash
git add .

git commit -m 'implemented playwright testing for front-end ui'

git push
```

# Application and Testing Usage

## Front-end Application

```bash
docker compose up --build -d
```

- Homepage: http://localhost:8000
- Registration: http://localhost:8000/register
- Login: http://localhost:8000/login
- Swagger API: http://localhost:8000/docs

## Run Playwright Tests

Run in virtual environment with chromium installed:

```bash
pytest tests/e2e/test_auth_ui.py -v --no-cov
```

## Run all tests

```bash
pytest
```

# DockerHub Repository

https://hub.docker.com/repository/docker/dbal7/fais601_m14