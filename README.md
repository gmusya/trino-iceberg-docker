# Trino Connect Iceberg Demo

```
docker-compose up -d
docker exec -it trino trino
<run queries>
mc config host add minio http://localhost:9000 minio minio123
mc cp --recursive minio/warehouse .
```
