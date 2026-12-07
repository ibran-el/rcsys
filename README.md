# RollCall System (rcsys)

A Next.js app with a MongoDB-backed attendance API: a student is looked up by ID and each check-in is stored with a timestamp.

> **Status:** early prototype. The API works; the front-end page is still the default Next.js starter.

## Stack

Next.js 15 (React 19), Tailwind CSS 3, MongoDB (official Node.js driver).

## API

`POST /api/attendance` with a JSON body:

```json
{ "studentID": "S12345" }
```

| Status | Meaning |
| --- | --- |
| `201` | Attendance recorded |
| `400` | Missing `studentID`, or student not found |
| `405` | Method other than `POST` |
| `500` | Server error |

### Data model

Database `rollcallsysdb` with two collections:

- `students`: documents with a `student_id` field
- `attendance`: one document per check-in, with `student_id` and `date_time`

## Getting started

```bash
npm install
cp .env.example .env.local     # then set MONGODB_URI to your own connection string
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). Your `.env.local` is git-ignored; never commit it.
