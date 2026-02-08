# Introduction

In this book we're going to build an application called Pastem -- a JSON API for online clipboard service. What we're making is similar to [Pastebin](https://pastebin.com/).

Our API will support the following endpoints and action:

| Method | URL Pattern | Description |
| ------ | ----------- | ----------- |
| GET | /api/health | Show application health |
| POST | /api/register | Register a new user |
| POST | /api/tokens | Create a new authentication token |
| POST | /api/snippets | Create a new snippet |
| GET | /api/snippets | List snippets |
| GET | /api/snippets/:id | View a snippet |
| PATCH | /api/snippets/:id | Update a snippet |
| DELETE | /api/snippets/:id | Delete a snippet |

For database, we're going to use PostgreSQL.

## Prerequisite

### Background Knowledge
While I try my best to explain everything, it might be faster for you to understand the book if you have basic understanding of Gleam's syntax. Here are a list of sources for you to learn:
- [Gleam Tour](https://tour.gleam.run)

### Gleam 1.14
The information in this book is corect as of Gleam version 1.14. If you need help installing Gleam, refer to the [official documentation](https://gleam.run/getting-started/installing).

### Other Software

- curl (it should already be installed if you use Linux or MacOS)
