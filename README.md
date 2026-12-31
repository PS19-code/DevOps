## Architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[Maven Build and Tests]
    D --> E[Docker Build]
    E --> F[Docker Hub]
    F --> G[AWS EC2]
    G --> H[Spring Boot Application]
```
