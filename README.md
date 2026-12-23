# Render Spring AI

Spring Boot 4 + Spring MVC + Thymeleaf demo.

Visit `/` to see **hello render!**.

## Run locally

```bash
gradle bootRun
```

## Docker (multi-stage)

```bash
docker build -t render-spring-ai .
docker run --rm -p 8080:8080 render-spring-ai
```

Open http://localhost:8080.

## Render

Create a **Web Service**, choose the repository and **Docker** runtime, with `Dockerfile` at the repository root. Render provides the `PORT` environment variable; the app listens on `${PORT:8080}`. No GitHub Actions workflow is needed.
