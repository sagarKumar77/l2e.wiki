
|Info|Description|
|----------|-----------------|
|url|"/mapi/(version)/cities/"|
|method|GET|
|response|JSON array, where each object in the array has "name", "id" and "phone"|
|authentication required|No|

Sample Response
```json
[{"phone": "+91 80 3355 1000", "name": "Bangalore", "id": 1},
 {"phone": "+91 40 3355 1000", "name": "Hyderabad", "id": 3},
 {"phone": "+91 22 3355 1000", "name": "Mumbai", "id": 4},
 {"phone": "+91 20 3355 1000", "name": "Pune", "id": 5},
 {"phone": "+91 44 3355 1000", "name": "Chennai", "id": 6}]
```
