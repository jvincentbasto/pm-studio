# Path Parameters (Custom)

## Entry points

```sh
# main
# "/" == /main
/main

# current (for development/experimental)
/current

```

## Options

```sh
# root/entry
/main
/current



# env
# names:
dev, staging, prod
# ports:
:8000 # dev
:8100 # staging
:9000 # prod
# domains/subdomains:
dev.{domain}
staging.{domain}
prod.{domain} or {domain}



# server
# types: rest, graphql, rcp, websockets, etc

# rest:
expressjs, fastify, koa
nestjs, hapi
# graphql:
apollo/server, graphql-yoga
# rpc:
grpc/grpc-js, trpc/server
# websockets:
socket.io, ws, uWebSockets.js



# db
# models: sql, nosql, distrubuted, enterprise, vector
# tools: full mappers (orm, odm), query builders (semi-mappers)
# sql types: sqlite, mysql/mariadb, postgresql, sql server


# drivers:
# sql:
better-sqlite3, mysql2, pg
# nosql:
mongodb, ioredis,
@aws-sdk/client-dynamodb, cassandra-driver, neo4j,
# distributed:
sequelize-cockroachdb, @yugabytedb/pg, etcd3
# enterprise:
oracledb, snowflake-sdk
# vector:
pgvector, @pinecone-database/pinecone, @qdrant/js-client-rest,
weaviate-client, chromadb


# query builders:
knexjs, kysely
# orm:
sequelize, prisma, drizzle, typeorm
# odm:
mongoose, ottoman



# version
v1, v2 # "/" == /v1
current # current version
```

## Options (Path Name Equivalents)

Naming "NPM packages" into its equivalent "Path Parameter" Names

- lowered case
- split by underscores
- brief, concise, appropriate, semi techinical term

### `Naming Convention`

```sh
# pkg
# servers
express
nestjs
apollo/server
socket.io
grpc/grpc-js
trpc/server
# dbs
@aws-sdk/client-dynamodb
sequelize-cockroachdb 
yugabytedb/pg
sequelize
prisma
drizzle



# widely known brand/names
express -> express js, express.js, expressjs
nestjs -> nest js
socket.io -> socket io, socketio
apollo/server -> apollo server, apollo
grpc/grpc-js -> grpc
trpc/server -> trpc server, trpc
@aws-sdk/client-dynamodb -> aws dynamodb



# split name by underscore (url standard):
expressjs -> express_js
nestjs -> nest_js
apollo/server -> apollo_server
socket.io -> socket_io
grpc/grpc-js -> grpc_grpc_js
trpc/server -> trpc_server



# compress names if:
# name has dot (.) extension
express.js -> expressjs
socket.io -> socketio



# use popular/widely known name:
✅ express -> expressjs
✅ expressjs, express js -> express
✅ nestjs, nest js -> nestjs
✅ apollo/server, apollo server -> apollo
✅ grpc/grpc-js -> grpc
✅ trpc/server, trcp server -> trpc
# split, popular key names (provider: aws, tool: dynamodb)
✅ @aws-sdk/client-dynamodb -> aws_dynamodb


# use pattern: tool-db 
sequelize-cockroachdb -> sequelize_cockroachdb 
yugabytedb/pg -> pg_yugabytedb
sequelize -> sequelize_{db}
prisma -> prisma_{db}
drizzle -> drizzle_{db}



# omit name if: 
# name has word "js"
✅ expressjs -> express
❌ nestjs -> next # widely known as "nestjs"

# name has word "server" (optional)
✅ apollo/server -> apollo
✅ trpc/server -> trpc

# redundant name
# split, omit js, omit redundant name 
✅ grpc/grpc-js -> grpc_grpc_js -> grpc_grpc -> grpc_grpc 
# split, omit
❌ grpc/grpc-js -> grpc_grpc_js -> grpc_grpc 

```

### `JS Keys`

```js
// key names:
// use popular/widely known name
// specific (optional)

const sample = {
  // ✅ popular
  express: [],
  expressJs: [],
  nestJs: [],
  apollo: [],
  grpc: [],
  trpc: [],
  // specific (optional)
  appoloServer: [],
  trpcServer: [],
  // ❌
  nest: [], // popular as "nestjs"
}


```

### `Server Path Names`

```js
// rest:
// expressjs, fastify, koa, nestjs, hapi
const rest = {
  express: ["express", "express_js", "expressjs"],
  expressJs: ["express", "express_js", "expressjs"],
  fastify: ["fastify"],
  koa: ["koa"],
  nestJs: ["nestjs", "nest_js"],
  hapi: ["hapi"],
}

// graphql:
// apollo/server, graphql-yoga
const graphql = {
  apollo: ["apollo_server", "apollo"], 
  apolloServer: ["apollo_server", "apollo"], 
  graphqlYoga: ["graphql_yoga"],
}

// rpc:
// grpc/grpc-js, trpc/server
const rpc = {
  grpc: ["grpc"], 
  trpc: ["trpc_server", "trpc"],
  trpcServer: ["trpc_server", "trpc"],
}

// websockets:
// socket.io, ws, uWebSockets.js
const websockets = {
  socketIo: ["socket_io", "socketio"], 
  ws: ["ws"], 
  uWebSockets: ["u_web_sockets"],
}


// servers
const servers = {
  rest, 
  graphql, 
  rpc, 
  websockets,
}

```

### `DB Path Names`

```js
// drivers:
// sql:
// better-sqlite3, mysql2, pg
const sql = {
  betterSqlite3: ["sqlite3"], 
  sqlite3: ["sqlite3"], 
  mysql2: ["mysql2"], 
  pg: ["pg"], 
}

// nosql:
// mongodb, ioredis, @aws-sdk/client-dynamodb, cassandra-driver, neo4j,
const nosql = {
  mongodb: ["mongodb"], 
  ioredis: ["ioredis"], 
  awsDynamoDb: ["aws_dynamodb"], 
  cassandraDriver: ["cassandra"], 
  neo4j: ["neo4j"], 
}

// distributed:
// sequelize-cockroachdb, @yugabytedb/pg, etcd3
const distributed = {
  sequelizeCockroachdb: ["sequelize_cockroachdb"],
  yugabytedbPg: ["pg_yugabytedb"],
  etcd3: ["etcd3"],
}

// enterprise:
// oracledb, snowflake-sdk
const enterprise = {
  oracledb: ["oracledb"], 
  snowflake: ["snowflake"], 
}

// vector:
// pgvector, @pinecone-database/pinecone, @qdrant/js-client-rest, weaviate-client, chromadb
const vector = {
  pgvector: ["pgvector"], 
  pinecone: ["pinecone"], 
  qdrant: ["qdrant"], 
  weaviate: ["weaviate"], 
  chromadb: ["chromadb"], 
}



// query builders:
// knexjs, kysely
const queryBuilders = {
  knexjs: ["knexjs"], 
  kysely: ["kysely"], 
}

// orm:
// sequelize, prisma, drizzle, typeorm
const orm = {
  sequelize: ["sequelize_{db}"], 
  prisma: ["prisma_{db}"], 
  drizzle: ["drizzle_{db}"], 
  typeorm: ["typeorm_{db}"], 
}

// odm:
// mongoose, ottoman (sql/mongodb)
const odm = {
  mongoose: ["mongoose"], 
  ottoman: ["ottoman"], 
}
```

## Default Values

```js
// default
const defaults = {
  server: "express",
  db: "mongoose",
  version: "",
};

// current (sample)
const current = {
  server: "fastify",
  db: "mysql2",
  version: "",
};

//
const paths = {
  default: {
    dev: {
      ...defaults,
    },
    staging: {
      ...defaults,
    },
    prod: {
      ...defaults,
    },
  },
  current: {
    dev: {
      ...current,
      version: "",
    },
    staging: {
      ...current,
      version: "v1",
    },
    prod: {
      ...current,
      version: "v1",
    },
  },
};
```

## Patterns

```sh
# path params
{localhost}/{entry}/{env}/{server}/{db}/{version}
{domain}/{entry}/{env}/{server}/{db}/{version}

# local ports
{localhost:port}/{entry}/{server}/{db}/{version}

# live
{env}.{domain}/{entry}/{server}/{db}/{version}
{domain}/{entry}/{server}/{db}/{version} # prod


# samples
# omitted path params are equal to the default values

# default equivalents
# assuming current version is v1

# path
{localhost}/main/dev/express/mongoose/v1
{localhost}/dev/express/mongoose/v1
{localhost}/express/mongoose/v1
{localhost}/mongoose/v1
{localhost}/v1
{localhost}

# ports
{localhost:3000}/main/express/mongoose/v1
{localhost:3000}/express/mongoose/v1
{localhost:3000}/mongoose/v1
{localhost:3000}/v1
{localhost:3000}
{localhost}

# live (dev)
dev.{domain}/main/express/mongoose/v1
dev.{domain}/express/mongoose/v1
dev.{domain}/mongoose/v1
dev.{domain}/v1
dev.{domain}

# live (prod)
{domain}/main/express/mongoose/v1
{domain}/express/mongoose/v1
{domain}/mongoose/v1
{domain}/v1
{domain}

```
