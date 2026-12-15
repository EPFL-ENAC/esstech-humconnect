# Both stages start from Chainguard's Wolfi base: glibc, few packages, patched
# daily. The venv is built against the libc and the Python that run it.
# The digest pins the content of the tag.
FROM cgr.dev/chainguard/wolfi-base:latest@sha256:cfff18f50a493b2187d38f35387a4ba2c906ecbc9fc80c3434fdb526837ed063 AS builder

# git fetches enacit4r-auth, a git dependency. uv and git stay in this stage.
RUN apk add --no-cache python-3.13 uv git

WORKDIR /app
# The venv is outside /app: uvicorn --reload watches /app.
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy \
    UV_PYTHON=/usr/bin/python3.13 UV_PYTHON_DOWNLOADS=never \
    UV_PROJECT_ENVIRONMENT=/opt/venv

# uv.lock gives the versions. meditron-mcp is a workspace member: uv installs
# it into the venv. The app itself runs from /app.
COPY uv.lock pyproject.toml /app/
COPY mcps /app/mcps
RUN uv sync --frozen --no-dev --no-editable --no-install-project

# Runtime: Python only, no uv, no pip, no git.
FROM cgr.dev/chainguard/wolfi-base:latest@sha256:cfff18f50a493b2187d38f35387a4ba2c906ecbc9fc80c3434fdb526837ed063

RUN apk upgrade --no-cache && apk add --no-cache python-3.13

COPY --from=builder /opt/venv /opt/venv

WORKDIR /app
COPY alembic.ini /app/
COPY start.sh /app/
COPY api /app/api
COPY migrations /app/migrations

# The nonroot user of the image, numeric so that runAsNonRoot can check it.
USER 65532:65532
ENV PATH="/opt/venv/bin:$PATH" PYTHONUNBUFFERED=1
EXPOSE 8000

ENTRYPOINT ["sh", "start.sh"]
