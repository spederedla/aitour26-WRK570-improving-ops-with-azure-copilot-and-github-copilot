# Build stage - install dependencies
FROM python:3.12.7-alpine AS builder

WORKDIR /tmp

# Copy requirements and install to user site-packages
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# Runtime stage - minimal production image
FROM python:3.12.7-alpine

# Security metadata and build arguments
ARG APP_VERSION=0.1.0
LABEL security.scan="enabled" \
      maintainer="AKS Store Demo" \
      description="AI Service for AKS Store Demo"

# Create non-root user for security (UID 1001)
RUN addgroup -g 1001 appuser && \
    adduser -D -u 1001 -G appuser appuser

WORKDIR /app

# Copy Python dependencies from builder stage
COPY --from=builder /root/.local /home/appuser/.local

# Copy application code with proper ownership
COPY --chown=appuser:appuser . .

# Set security-focused environment variables
ENV APP_VERSION=$APP_VERSION \
    PATH=/home/appuser/.local/bin:$PATH \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

# Switch to non-root user for runtime security
USER appuser

# Expose port 5001 for the FastAPI application
EXPOSE 5001

# Health check - verify service is responding
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD python -c "import socket; socket.create_connection(('localhost', 5001), timeout=2)" || exit 1

# Start the FastAPI application
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "5001"]