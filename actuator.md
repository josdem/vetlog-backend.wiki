## Health endpoint

https://vetlog-backend.josdem.io/actuator/health

Expected output:

```json
{
  "status": "UP"
}
```

## Info endpoint

https://vetlog-backend.josdem.io/actuator/info

Expected output:

```json
{
  "build": {
    "artifact": "vetlog-backend",
    "name": "vetlog-backend",
    "time": "2025-09-25T12:56:29.151Z",
    "version": "1.2.0",
    "group": "com.josdem.vetlog"
  }
}
```

where:
- `${time}` is the building time
- `${version}` is the latest version

