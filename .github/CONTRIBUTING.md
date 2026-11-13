# Contributing to FastAPI-fullStack-

Thank you for your interest in contributing! This is a learning project, so all constructive contributions are welcome.

## Quick Start

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/your-feature`
3. Make your changes
4. Run tests (when available): `pytest`
5. Submit a Pull Request

## Code Style

- **Python**: Follow PEP 8, use `black` for formatting, `ruff` for linting
- **JavaScript/React**: Use Prettier, ESLint with React hooks rules
- **Commits**: Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, etc.)

## Development Setup

```bash
# Backend
python -m venv .venv
source .venv/bin/activate  # or .venv\Scripts\Activate.ps1 on Windows
pip install -r requirement.txt
cp .env.example .env  # Configure your MySQL credentials
uvicorn main:app --reload

# Frontend (in separate terminal)
cd frontend
npm install
npm start
```

## Pull Request Process

1. Ensure your code passes linting/formatting
2. Update documentation if you change APIs or add features
3. Add tests for new functionality
4. Keep PRs focused — one feature/fix per PR
5. Link related issues in PR description

## Security

- Never commit real credentials
- Use `.env` for configuration
- Report security issues privately

## Questions?

Open an issue with the `question` label.
