# Backend Dockerfile
FROM python:3.10-slim

WORKDIR /app

# Install system dependencies if needed (e.g. for potential pg driver later)
# RUN apt-get update && apt-get install -y gcc

# Copy requirements from the backend directory
COPY backend/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the backend directory into the container
COPY backend/ backend/

# Create __init__.py to ensure it's treated as a package (just in case)
RUN touch backend/__init__.py

# Expose port (internal)
EXPOSE 8000

# Run the application
# Host 0.0.0.0 is crucial for Docker networking
CMD ["uvicorn", "backend.main:app", "--host", "0.0.0.0", "--port", "8000"]
