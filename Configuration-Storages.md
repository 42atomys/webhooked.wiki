# Storage types

[Redis](#Redis)  
[Postgresql](#Postgresql)  

## Redis

Redis storage use the [Pub/Sub](https://redis.io/topics/pubsub) to send data on an event stream storage.

```yaml
type: redis
specs:
  # Host of the redis you want to use
  host: redis.default.svc.cluster.local
  # Port of the Redis Server
  port: 6379
  # Username used to log in
  username: 'foo'
  # Password used to log in
  password: 'bar'
  # In which database do you want to store your data
  database: 0
  # In which channel you want to send the data
  channel: example-webhook
```

## Postgresql

Postgresql storage push data on a column of a configuration table in string format

```yaml
type: postgresql
specs:
  # Database URL of your Postgres Server
  database_url: 'postgresql://user:password@postgres.default.svc.cluster.local:5432/database'
  # In which table you want to store the data
  table_name: 'webhooks_deliveries'
  # In which column you want to store the data (data is send in string format on this field)
  data_field: 'raw_data'
```