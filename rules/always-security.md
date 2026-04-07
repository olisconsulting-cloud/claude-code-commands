# Security & Data Privacy

- NEVER commit .env, .env.local, or files containing secrets
- Store API keys and secrets EXCLUSIVELY in .env files
- Verify .gitignore on every new project — must include .env, node_modules, __pycache__
- Validate all external data before processing (user input, API responses)
- NEVER log credentials, tokens, or passwords
- Use parameterized queries — never string concatenation for database queries
- HTTPS is mandatory for all external connections
- Check dependencies regularly for known vulnerabilities
