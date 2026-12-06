# Location: `/docker/Dockerfile`

FROM mongo:7.0

# Set working directory
WORKDIR /app

# Install additional tools
RUN apt-get update && apt-get install -y \
    curl \
    jq \
    vim \
    && rm -rf /var/lib/apt/lists/*

# Copy configuration files
COPY config/mongodb.conf /etc/mongod.conf
COPY config/mongodb-rs.conf /etc/mongod-rs.conf

# Copy initialization scripts
COPY docker/init/00_bootstrap.js /docker-entrypoint-initdb.d/

# Copy all project scripts
COPY scripts/ /app/scripts/
COPY data/ /app/data/
COPY tests/ /app/tests/

# Set permissions
RUN chmod +x /docker-entrypoint-initdb.d/00_bootstrap.js
RUN chmod -R +r /app/

# Create data directories
RUN mkdir -p /data/db /data/configdb /var/log/mongodb

# Install Python and the dependencies for data generation.
# mongo:7.0 is based on Ubuntu 22.04, whose Python is 3.10, but the pinned
# generator dependencies need Python >= 3.11 (pymongo >= 4.19). uv installs a
# standalone Python 3.12 (the version CI tests with) into a virtual environment
# that is first on PATH, so `python3` in the container is that interpreter.
COPY --from=ghcr.io/astral-sh/uv:0.13.13 /uv /usr/local/bin/uv
ENV UV_PYTHON_INSTALL_DIR=/opt/python
COPY data/generators/requirements.txt /tmp/
RUN uv venv --python 3.12 /opt/venv \
    && uv pip install --python /opt/venv/bin/python --no-cache -r /tmp/requirements.txt
ENV PATH="/opt/venv/bin:${PATH}"
RUN python3 -c "import sys, faker, pymongo; print(sys.version.split()[0], faker.VERSION, pymongo.version)"

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD mongosh --eval "db.adminCommand('ping')" --quiet || exit 1

# Expose MongoDB port
EXPOSE 27017

# Default command
CMD ["mongod", "--config", "/etc/mongod.conf"]
