# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Workspace Overview

This is a multi-project development workspace focused on web development, scientific computing, and educational resources. The workspace contains numerous independent projects primarily using Django/Python for web development, Julia for scientific computing, and TypeScript/React for frontend applications.

## Common Development Commands

### Modern Python Projects (uv-based)

For projects with pyproject.toml and uv.lock:

```bash
# Install dependencies
uv sync --all-extras

# Run tests
uv run pytest

# Linting and formatting
uv run python devtools/lint.py

# Build package
uv build

# Type checking (if configured)
uv run basedpyright
```

### Django Projects

For Django applications with manage.py:

```bash
# Database operations
python manage.py migrate
python manage.py makemigrations

# Development server
python manage.py runserver

# Run tests
python manage.py test

# Create superuser
python manage.py createsuperuser

# Static files
python manage.py collectstatic
```

For Django projects with Docker:

```bash
# Build and run with Docker
docker-compose up --build

# Or use convenience script if available
./do.sh
```

### Julia Projects

For Julia projects with Project.toml:

```julia
# Activate project environment
using Pkg
Pkg.activate(".")
Pkg.instantiate()

# Run tests
Pkg.test()

# Build documentation (if docs/ exists)
julia docs/make.jl
```

### TypeScript/React Projects

For the openid-federation-browser and other React projects:

```bash
npm install
npm start      # Development server
npm run build  # Production build
npm run lint   # Run linting
npm test       # Run tests
```

### Python Projects with Pipenv

For projects with Pipfile:
```bash
pipenv install
pipenv shell
pipenv run python script.py
```

### Python Projects with requirements.txt

```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Code Architecture

### Major Project Categories

1. **Django Web Development** - Extensive Django ecosystem:
   - `Django-5-By-Example/` - Complete 17-chapter Django tutorial with Docker support
   - `Django-WebApp/`, `Django-WebApp.kh/` - Basic Django applications
   - `djuvr/`, `djvu-00/`, `djvu-01/` - Modern Django with uv package manager
   - `djt1/`, `djtut/`, `djangotutorial/` - Django learning projects
   - `hi-djon/`, `pydjan_01/` - Additional Django experiments

2. **Full-Stack Applications** - Django + React:
   - `fullstackProjects/uv-django-react/` - Modern full-stack template
   - `uv-django-react/`, `uvdj/` - Django REST API with React frontend
   - `rejang/` - Full-stack application with modern tooling
   - `djanReacListView.py/` - Django/React hybrid components

3. **Modern Python with uv**:
   - `modrn-uv/`, `simple-modern-uv/` - uv project templates
   - `uvproj-01/` - Comprehensive uv-based project with full tooling
   - `urdv/` - Modern Python package with testing and CI/CD

4. **Julia Scientific Computing**:
   - `tutorials.jl/` - Extensive tutorial series (Series 01-10)
   - `juliaHowto/`, `julPg0/` - Julia development projects
   - `tryit/` - Julia experimentation workspace

5. **Python Data Science & Education**:
   - `Py3.pyt/` - Comprehensive Jupyter notebook collection
   - `pyNBooks.pyt/` - 34 Python learning notebooks
   - `FuncPyth-01.pyt/`, `funcPythProg/` - Functional programming in Python
   - `yardat.pyt/` - Data analysis projects

6. **Frontend Applications**:
   - `openid-federation-browser/` - React/TypeScript OpenID federation tool
   - Uses Vite, TypeScript, ESLint, Prettier

7. **Specialized Tools**:
   - `heIam/` - Identity management project
   - `i2Gpt-01/` - Python web scraper for Grouper wiki

### Key Patterns

1. **Python Package Structure**: Modern Python projects use:
   - `src/` directory for source code
   - `pyproject.toml` for configuration
   - `uv.lock` for dependency locking
   - `tests/` for test files
   - `devtools/` for development scripts

2. **Django Structure**: Standard Django layout:
   - Apps in project root or `apps/` directory
   - `manage.py` for management commands
   - `requirements.txt` or `pyproject.toml` for dependencies
   - Docker support via `docker-compose.yml` and `Dockerfile`

3. **Testing Approaches**:
   - Python: pytest for uv projects, Django test framework for Django
   - Julia: Built-in test framework with `Pkg.test()`
   - TypeScript: Jest/Vitest for unit tests, Cypress for E2E

4. **Documentation**: Projects use various approaches:
   - Julia: Documenter.jl for API docs
   - Python: Jupyter notebooks for tutorials
   - Django: Extensive comments and README files

## Important Notes

1. **Mixed Dependency Management**: Projects use different package managers:
   - Modern Python: uv (preferred for new projects)
   - Legacy Python: pip/pipenv
   - Julia: Pkg
   - JavaScript: npm

2. **Docker Usage**: Many Django projects include Docker support. Check for `docker-compose.yml` and `Dockerfile`.

3. **Development Scripts**: Look for `do.sh`, `Makefile`, or custom scripts in project roots for common tasks.

4. **Environment Activation**: Always activate the appropriate environment before working:
   - Python venv: `source venv/bin/activate`
   - Pipenv: `pipenv shell`
   - Julia: `Pkg.activate(".")`

5. **Testing Before Commits**: Run appropriate tests based on project type:
   - Django: `python manage.py test`
   - uv Python: `uv run pytest`
   - Julia: `Pkg.test()`

6. **Multiple Git Repositories**: Many subdirectories are independent git repositories. Check git status within each project directory.