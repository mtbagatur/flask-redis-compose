# flask-redis-compose

A small Flask app with a Redis hit counter, run with Docker Compose. Tests run in their own container with `docker-compose.test.yml`.

```sh
docker compose up --build                 # app on http://localhost:5000
docker compose -f docker-compose.test.yml up --build --abort-on-container-exit   # tests
```

- `app.py`: Flask app; `test_app.py`: tests
- `Dockerfile`, `Dockerfile.test`: app and test images
- `.github/workflows/ci.yml`: builds the image and pushes it to Docker Hub on every push to `main`

MIT license.
