### To execute using curl

#### Store pets in memory

```bash
curl -H "Content-Type: application/json" -X POST -d '{"petsIds": [1,2]}' 'http://localhost:8084/geolocation/storePetLocation'
```

#### Store pet's location

```bash
curl -H "Content-Type: application/json" -H "token: userToken" -X POST -d '{"petIds": [1,2], "latitude": 19.376699, "longitude": -99.211900}' 'http://localhost:8084/geolocation/storeLocation'
```

#### Gets pet's location

```bash
curl -H "Content-Type: application/json" -H "token: userToken" -X POST 'http://localhost:8084/geolocation/storeLocation/1'
```

#### Remove all pet's location

```bash
curl -H "Content-Type: application/json" -H "token: userToken" -X DELETE 'http://localhost:8084/geolocation/removeAll'
```

#### Remove some pet's location based on its ids

```bash
curl -H "Content-Type: application/json" -H "token: userToken" -X DELETE -d '{"petsIds": [2]}' 'http://localhost:8084/geolocation/storeLocation'
```