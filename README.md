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