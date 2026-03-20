FROM python:3.13-slim

WORKDIR /app

COPY proto /app/proto
COPY sensor /app/sensor

RUN pip install --no-cache-dir grpcio grpcio-tools
RUN python -m grpc_tools.protoc -I /app --python_out=/app --grpc_python_out=/app /app/proto/telemetry.proto

ENV PYTHONUNBUFFERED=1
CMD ["python", "-m", "sensor.sensor_client"]
