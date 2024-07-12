## Requirements
- GO
- Docker
- [DomainUtils](https://github.com/RouteHub-Link/DomainUtils)
- Some knowledge about GraphQL and [gqlgen](github.com/99designs/gqlgen)

## Run

### Host Domain Utility Asynq Task Manager & API
```shell
git clone https://github.com/RouteHub-Link/DomainUtils
cd DomainUtils
docker compose up -d
cd ..
```

### Run GraphQL API
```shell
git clone https://github.com/RouteHub-Link/RouteHub.Service.GraphQL
cd RouteHub.Service.GraphQL
go run .
```

The API relies on [DomainUtils](https://github.com/RouteHub-Link/DomainUtils) for site validation and DNS record validation. Without it, the project will function but will produce errors. While it's not necessary for development purposes, it is highly recommended for related tasks.