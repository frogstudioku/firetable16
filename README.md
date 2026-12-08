# Firetable

Firetable is a browser-based workspace application. The current repository contains a standalone `index.html` frontend using Firebase JavaScript SDK (compat) for Authentication and Cloud Firestore.

## Repository status

- Frontend entry point: `index.html`
- Firebase project configured in the frontend: `firetable-production`
- Authentication: Firebase Authentication (Email/Password flow is implemented in the frontend)
- Cloud data path currently used by `index.html`: `users/{uid}/appData/main`
- Firestore document currently stores the user's application state in the `state` field, plus `updatedAt` and `schemaVersion`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Firetable frontend |
| `firestore.rules` | Restricts the current user-state document to its authenticated owner |
| `firestore.indexes.json` | Firestore composite index configuration (currently no custom indexes declared) |
| `firebase.json` | Firebase CLI configuration for Firestore Rules and indexes |
| `.firebaserc` | Associates this repository with the `firetable-production` Firebase project |
| `.gitignore` | Excludes local tooling, environment files, and private credentials |

## Current Firestore data model

The current frontend reads and writes this document:

```text
users/
  {firebaseAuthUid}/
    appData/
      main
        state
        updatedAt
        schemaVersion
```

This is the data model currently implemented in `index.html`. It is not yet a normalized multi-workspace / multi-record database. The frontend currently checks serialized state size before writing; larger workspaces will need a database migration and corresponding frontend changes before they can exceed the single-document design.

## Security notes

1. Never commit Firebase Admin SDK service-account JSON files, private keys, OAuth client secrets, access tokens, or passwords.
2. The Firebase Web API key in `index.html` is a client identifier and is expected to be visible in browser code. Restrict the key to the required APIs and authorized websites in Google Cloud Console.
3. Firestore Security Rules are the actual data-access boundary. The included rules only allow an authenticated user to read/write their own `appData/main` document.
4. Do not deploy permissive rules such as `allow read, write: if true;`.
5. Test Authentication and Firestore Rules in the Firebase Emulator or Rules Playground before relying on the production database.

## Firebase project

The frontend configuration currently points to `firetable-production`. `.firebaserc` and `firebase.json` are set to that project. Confirm that this is the intended project before using Firebase CLI commands.

## Firebase CLI (optional)

Install Firebase CLI and sign in:

```bash
npm install -g firebase-tools
firebase login
```

Validate the active project:

```bash
firebase use
```

Deploy only Firestore rules and indexes:

```bash
firebase deploy --only firestore:rules,firestore:indexes
```

These commands deploy to Firebase; committing files to GitHub alone does not publish Firestore Rules.

## Important development notes

- The current frontend uses Firebase JavaScript SDK compat version `10.14.1` from the Google CDN.
- The frontend currently uses a single Firestore document per user. Do not assume that workspace-level sharing or granular roles are enforced by the current Firestore data model.
- Any future schema changes must be accompanied by matching frontend changes and stricter, tested Firestore Rules.
- Keep production credentials and service-account keys outside this public repository.
