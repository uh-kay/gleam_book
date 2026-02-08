# Database Setup

Before we begin writing handler for our snippets, let's see how to make the data on the server persist using PostgreSQL database. I'm not going to explain how to install and setup PostgreSQL, you can refer to the many resources out there for the specific OS or use this [guide](https://www.docker.com/blog/how-to-use-the-postgres-docker-official-image/) for Docker.

I use this `docker-compose.yml` file to setup the database:
```yaml
services:
  postgres:
    image: postgres:18-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: root
      POSTGRES_PASSWORD: password
      POSTGRES_DB: pastem
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql

volumes:
  postgres_data:
```
`init.sql`
```sql
CREATE EXTENSION IF NOT EXISTS citext;
```

Then run `docker compose up -d`, and a new database `pastem` will be created along with the `citext` extension.

For migrations I usually use [goose](https://github.com/pressly/goose), but feel free to use other tool you're more familiar with. Put this inside `.env`:
```bash
DATABASE_URL=postgres://root:password@localhost:5432/pastem?sslmode=disable
GOOSE_DRIVER=postgres
GOOSE_DBSTRING=postgres://root:password@localhost:5432/pastem
GOOSE_MIGRATION_DIR=./migrations
```

Inside `server` directory, run `goose create -s create_snippets_table sql`. It'll create a new empty SQL file. Inside it write this:
```sql
-- +goose Up
-- +goose StatementBegin
CREATE TABLE IF NOT EXISTS snippets (
    id bigserial primary key,
    author bigint not null,
    title varchar(255) not null,
    content text not null,
    expires_at bigint not null,
    updated_at bigint not null,
    created_at bigint not null
);
-- +goose StatementEnd

-- +goose Down
-- +goose StatementBegin
DROP TABLE IF EXISTS snippets;
-- +goose StatementEnd
```
