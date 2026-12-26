# Money expense tracker: API

The REST API for my [money expense tracker](https://github.com/vss021/Money-Expense-Tracker-App-), built with Node.js, Express and MongoDB.

## Run it

You need Node.js and a MongoDB database. Put your own connection string in `db/db.js`, then:

```bash
npm install
npm start
```

The API runs at http://localhost:5000.

## Endpoints

All paths start with `/api/v1`.

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/add-income` | Add income |
| GET | `/get-incomes` | List income |
| DELETE | `/delete-income/:id` | Delete income |
| POST | `/add-expense` | Add an expense |
| GET | `/get-expenses` | List expenses |
| DELETE | `/delete-expense/:id` | Delete an expense |

Example body for both `add` endpoints:

```json
{
  "title": "Freelance work",
  "amount": 500,
  "category": "freelancing",
  "description": "Landing page",
  "date": "2023-12-01"
}
```

This is a learning project without user accounts, so all data is shared.
