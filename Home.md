Lab Configuration Api -

###### POST /user/1/lab-configuration -  <br>
```
{
  "kit": {
    "id":1,
    "name":"A03 Covid19"    
  },
  "machineType": {
    "id":1,
    "name": "Quant Studio",
    "wells": 86,
  },
  ... 
}
```

###### GET /user/1/lab-configuration-  <br>
Response format
```
{
  "id":123,
  "user":{},
  "kit": {
    "id":1,
    "name":"A03 Covid19"    
  },
  "machineType": {
    "id":1,
    "name": "Quant Studio",
    "wells": 86,
  }  
}
```
###### GET /lab-configuration-  <br>
Response format
```
{
  "id":123,
  "user":{
    "id": 11,
    "name": "Aakriti",
  },
  "kit": {
    "id":1,
    "name":"A03 Covid19"    
  },
  "machineType": {
    "id":1,
    "name": "Quant Studio",
    "wells": 86,
  }  
}
```

