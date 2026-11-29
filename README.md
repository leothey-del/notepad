# NoteAWS

NoteAWS is a serverless-style personal notes application built with Next.js and Amazon Cognito. It supports account sign-in and sign-up, note creation and editing, automatic saving, note listing, slug-based navigation, and note deletion.

The frontend communicates directly with AWS Cognito and external API endpoints. The API/Lambda and database infrastructure is not included in this repository.

## Features

- Cognito login, sign-up, email verification, and first-login password challenge
- Route protection through middleware and client-side authentication checks
- Create and edit notes with title and body fields
- Debounced autosave after 400 ms
- Save status feedback: saving, saved, or error
- Notes list sorted by `updatedAt`
- SEO-friendly note slugs with ID-based fallback slugs
- Confirm-before-delete note workflow
- TanStack Query cache invalidation and stale-time handling
- Responsive interface with Tailwind CSS

## Tech Stack

- Next.js 16 App Router
- React 19
- TypeScript
- Tailwind CSS 4
- Amazon Cognito Identity Provider SDK
- TanStack React Query
- React Hook Form
- AWS API/Lambda endpoints over `fetch`
- Lucide React icons

## Application Routes

| Route | Description |
| --- | --- |
| `/` | Home page and saved notes list |
| `/login` | Sign in, sign up, verification, and password challenge |
| `/new` | Create a new note |
| `/notes` | Alternate notes list view |
| `/<slug>` | Open an existing note by title slug or note ID |

## Environment Variables

Create a `.env.local` file in the `my-app` directory:

```env
NEXT_PUBLIC_COGNITO_REGION=your-cognito-region
NEXT_PUBLIC_COGNITO_CLIENT_ID=your-cognito-app-client-id
NEXT_PUBLIC_SAVE_NOTE_API_URL=https://your-api/save
NEXT_PUBLIC_LIST_NOTES_API_URL=https://your-api/list
NEXT_PUBLIC_DELETE_NOTE_API_URL=https://your-api/delete
```

`NEXT_PUBLIC_DELETE_NOTE_API_URL` is optional. If it is missing, note deletion falls back to `NEXT_PUBLIC_SAVE_NOTE_API_URL`.

Because these variables use the `NEXT_PUBLIC_` prefix, Next.js exposes them to the browser. Do not put secrets or server-only credentials in them.

## API Contract

The frontend sends Cognito identity information and note data in JSON requests.

### Save a note

- Method: `POST`
- Endpoint: `NEXT_PUBLIC_SAVE_NOTE_API_URL`
- Body:

```json
{
  "id": "optional-existing-note-id",
  "title": "Note title",
  "content": "Note body",
  "userId": "Cognito subject ID"
}
```

The response is expected to include a saved note object. Supported identity fields are `id` and `noteId`, and optional fields include `title`, `content`, `userId`, and `updatedAt`.

### List notes

- Method: `GET`
- Endpoint: `NEXT_PUBLIC_LIST_NOTES_API_URL`
- Authorization: Cognito ID token, when available
- Expected response: an array of note objects

The notes list also accepts an object shaped as `{ "notes": [...] }`.

### Delete a note

- Method: `DELETE`
- Endpoint: `NEXT_PUBLIC_DELETE_NOTE_API_URL`, or the save endpoint as fallback
- Body:

```json
{
  "id": "note-id",
  "noteId": "note-id",
  "slug": "optional-note-slug",
  "sk": "optional-sort-key",
  "userId": "Cognito subject ID"
}
```

Requests include the Cognito ID token in the `Authorization` header when a token is stored in the browser.

## Getting Started

Requirements:

- Node.js compatible with Next.js 16
- npm, pnpm, yarn, or bun
- A Cognito user pool and app client
- Three API endpoints or an API that implements save, list, and delete operations

Install dependencies:

```bash
npm install
```

Configure `.env.local`, then start the development server:

```bash
npm run dev
```

Open `http://localhost:3000`.

## Available Scripts

```bash
npm run dev    # Start the Next.js development server
npm run build  # Create a production build
npm start      # Run the production build
npm run lint   # Run ESLint
```

## Project Structure

```text
app/
  [slug]/           Dynamic route for opening an existing note
  components/       Navigation, auth, note, and status components
  hooks/            Autosave React hook
  lib/
    cognito/        Cognito client, auth operations, and token storage
    noteHelper.ts   Slug generation and note lookup
    notesApi.ts     Save, list, and delete API client
  login/            Login, sign-up, and verification UI
  new/              New note route
  notes/            Notes list route
  layout.tsx        Root layout and providers
  page.tsx          Auth-aware home page
  providers.tsx     TanStack Query provider
middleware.ts       Cookie-based route protection
public/             Static public assets
```

## Authentication Behavior

Cognito sign-in is handled in the browser with `USER_PASSWORD_AUTH`. Supported flows include:

- Standard sign-in
- New-password-required challenge
- Sign-up
- Sign-up confirmation with a verification code
- Automatic sign-in after successful verification

Cognito tokens are stored in `localStorage`. A lightweight `cognito_auth` cookie indicates login state to Next.js middleware, although `/` and `/login` remain public routes. The application still verifies the token-derived subject or username before loading protected note data in client components.

## How It Works

1. The user signs in or creates an account through Cognito.
2. Cognito tokens are saved in browser storage and exposed through auth helper functions.
3. React Query loads notes for the current Cognito subject or username.
4. The note editor watches title and content changes.
5. Changes are sent to the save API after a 400 ms debounce.
6. A successful save updates the note ID, browser URL, query cache, and save status.
7. Deletion sends the note identifier to the delete API and returns the user to the notes home page.
