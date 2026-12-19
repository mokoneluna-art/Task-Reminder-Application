# Task Reminder Application

A Node.js task reminder app with a small web form, an Express API, and a class-based notification design. You enter a task name, a reminder time, and a channel (email or SMS). The server validates the request, creates a `TaskReminder`, and simulates delivery by writing to the console.

**Live demo:** [https://task-reminder-application.onrender.com/](https://task-reminder-application.onrender.com/)

This repository is part of Pesa Mafisa's portfolio.

## Overview

The browser UI in `public/index.html` posts JSON to `/api/reminder`. `server.js` builds a `TaskReminder` from that payload, logs that the reminder was set, and sends a notification immediately through the selected channel. Each request is handled in memory for the duration of that call.

`main.js` is a command-line example of the same classes. It sets one past reminder and one future reminder, then uses `isDue()` to decide whether to send.

Email and SMS delivery is simulated. `EmailChannel` and `SmsChannel` print a tagged log line and return `true`.

## Architecture

Notification delivery uses a small class hierarchy in `channels.js`:

- `NotificationChannel` is the base class. Its `send(taskName, message)` method throws until a subclass implements it.
- `EmailChannel` and `SmsChannel` extend that base class and log `[EMAIL]` or `[SMS]` messages.

`TaskReminder.js` keeps a channel registry:

| Key     | Channel        |
| ------- | -------------- |
| `email` | `EmailChannel` |
| `sms`   | `SmsChannel`   |

`TaskReminder` owns validation and reminder behaviour:

- The task name must be a non-empty string. Characters `<` and `>` are stripped before the name is stored.
- The reminder time must match `YYYY-MM-DD HH:MM` and parse to a real date.
- The notification type is lowercased, then looked up in the registry. Only `email` and `sms` are accepted.
- `setReminder()` logs that the reminder was set.
- `sendNotification()` builds a message and calls `send()` on the matching channel.
- `isDue(now)` returns whether the given time (default: now) is at or after the reminder time.

To add another channel, extend `NotificationChannel`, implement `send()`, and register the new instance in `CHANNEL_REGISTRY`.

## API behaviour

The server listens on `process.env.PORT`, or `3000` when that variable is unset. Static files are served from `public/`, so `GET /` returns the reminder form.

### `POST /api/reminder`

Request body (`Content-Type: application/json`):

```json
{
  "taskName": "Buy milk",
  "reminderTime": "2026-12-20 09:00",
  "notificationType": "email"
}
```

The form converts the browser `datetime-local` value by replacing `T` with a space, which produces the `YYYY-MM-DD HH:MM` format the API expects.

On success the handler creates a `TaskReminder`, calls `setReminder()` and `sendNotification()`, and returns HTTP 200:

```json
{
  "success": true,
  "message": "Success! Your reminder for \"Buy milk\" has been set."
}
```

On validation failure it returns HTTP 400:

```json
{
  "success": false,
  "message": "Task name cannot be empty."
}
```

Typical error messages:

| Condition | Message |
| --------- | ------- |
| Empty or missing task name | `Task name cannot be empty.` |
| Reminder time in another format | `Reminder time must be in 'YYYY-MM-DD HH:MM' format.` |
| Time matches the pattern but is not a real date | `Reminder time is not a valid date.` |
| Channel other than email or SMS | `Unsupported notification type: <value>` |

## Project layout

```
.
├── channels.js         # NotificationChannel, EmailChannel, SmsChannel
├── TaskReminder.js     # Reminder class, validation, and channel registry
├── server.js           # Express server and POST /api/reminder
├── public/index.html   # Web form
├── main.js             # Command-line demonstration
├── tests.js            # Console test cases TC-01 to TC-05
└── package.json        # Express dependency
```

## Getting started

You need [Node.js](https://nodejs.org/) and npm.

1. Clone the repository and open the project folder.
2. Install dependencies:

```bash
npm install
```

3. Start the server:

```bash
node server.js
```

4. Open [http://localhost:3000](http://localhost:3000).

## Tests

Run the project tests with:

```bash
node tests.js
```

The script prints results for five cases:

- **TC-01 / TC-02:** a past email reminder is due and is sent; a future SMS reminder is not due.
- **TC-03:** an empty task name is rejected.
- **TC-04:** an unsupported channel (`push`) is rejected.
- **TC-05:** a reminder time in the wrong format is rejected.

To run the command-line demonstration:

```bash
node main.js
```

## Licence

ISC
