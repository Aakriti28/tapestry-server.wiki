Lab Configuration Api -

GET /user_id/lab -  <br>
                 ```{ "kits": [{"kit_id":1, "kit_name":"A03 Covid19"}, ...], ``` <br>
                 ```"machines": [{"machine_id":1, "machine_name":"Quant Studio", "wells":86}, ...] }```


GET /user_id/kits -  <br>
                 ```{ "kits": [{"kit_id":1, "kit_name":"A03 Covid19"}, ...] }``` <br>


GET /user_id/machines-  <br>
                 ```{ "machines": [{"machine_id":1, "machine_name":"Quant Studio", "wells":86}, ...] }```<br>

POST /user_id/lab -  sets a user's default kits and machines <br>
                 ```{ "kits": [{"kit_id":1, "kit_name":"A03 Covid19"}, ...], ``` <br>
                 ```"machines": [{"machine_id":1, "machine_name":"Quant Studio", "wells":86}, ...] }```

POST /user_id/kits-  sets a user's default kits <br>
                 ```{ "kits": [{"kit_id":1, "kit_name":"A03 Covid19"}, ...] }```

POST /user_id/lab -  sets a user's default machines <br>
                 ```{ "machines": [{"machine_id":1, "machine_name":"Quant Studio", "wells":86}, ...] }```

PUT /kit- adds a new kit in database <br>
                 ```{"kit_id":1, "kit_name":"A03 Covid19"}```

