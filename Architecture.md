# Architecture Explanation

This architecture follows a layered approach:

- **Nginx** handles HTTP traffic
- **Gunicorn** manages application workers
- **Application** runs privately on localhost

Each component has a single responsibility, reducing risk and complexity.

This separation becomes essential in real production systems.
