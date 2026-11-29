# Pizzeria API

A small REST API to manage pizza orders, made for the microservices course (ING3).
It's written in Rust with axum, and orders are stored in SQLite with sqlx.

## Run it

You need Rust installed. Then, from the project root:

```bash
cargo run
```

The server listens on port 3000. You can pick another port with the `PORT` variable:

```bash
PORT=8080 cargo run
```

The database (`pizzeria.db`) is created on first launch, and the migration runs on its own.
Run the command from the project root, otherwise the db file ends up somewhere else.

## API docs

Once the server is running, open http://localhost:3000/scalar.
You'll see every route there, and you can try them straight from the browser.

## Routes

| Method | Route | What it does | Success |
|---|---|---|---|
| GET | `/orders` | list all the orders, newest first | 200 |
| POST | `/orders` | create an order | 201 |
| GET | `/orders/{id}` | get one order | 200 |
| PUT | `/orders/{id}` | replace a whole order | 200 |
| PATCH | `/orders/{id}` | change only some fields | 200 |
| DELETE | `/orders/{id}` | delete an order | 204 |

Ids are UUIDs. When you create an order, the response has a `Location` header with its URL.

An order looks like this:

```json
{
  "id": "2de373ea-ea40-46ee-8897-cd279f5b7063",
  "pizza": "margherita",
  "qty": 2,
  "status": "pending",
  "created_at": "2026-11-29T18:56:07.396006039Z"
}
```

`status` is one of `pending`, `baking`, `ready` or `delivered`. A new order always starts as `pending`.

### Errors

- `404` if the order doesn't exist
- `422` if the pizza name is empty or if `qty` isn't between 1 and 20

## Try it with curl

```bash
# create an order
curl -i -X POST localhost:3000/orders \
  -H 'content-type: application/json' \
  -d '{"pizza": "margherita", "qty": 2}'

# list the orders
curl localhost:3000/orders

# put it in the oven
curl -X PATCH localhost:3000/orders/<id> \
  -H 'content-type: application/json' \
  -d '{"status": "baking"}'

# delete it
curl -X DELETE localhost:3000/orders/<id>
```

## How the code is organized

```
src/
  main.rs        starts everything: db, migrations, server
  http.rs        the router (routes + Scalar page)
  handlers.rs    one handler per route, turns HTTP into service calls
  errors.rs      turns service errors into HTTP status codes
  openapi.rs     the OpenAPI description used by Scalar
  service.rs     the business rules (checks pizza and qty, builds the orders)
  repository.rs  SQL queries
  models.rs      the Order type and the request bodies
migrations/      the SQL that creates the orders table
```

A request goes through the layers in this order: handler → service → repository → database.
