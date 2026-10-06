# How anonymous vault storage will work

## Goal

Let users create vaults, folders and files without an account, persisted in the browser's localStorage between sessions.

## Proposal

Three kinds of keys:

- **`atlas:meta`**: the list of vault IDs, the last-opened vault and the last login date.
- **`atlas:vault:{id}`**: the vault's name, timestamps and its **tree**, the layout of folders and file metadata (names, types, parent/child relationships). No file content.
- **`atlas:file:{id}`**: the actual content of one note or canvas, loaded only when the file is opened.

## Keys in localStorage

```
atlas:meta          -> { vaultIds: ["v1","v2"], lastOpenedVaultId: "v1", lastLogin: "2026/10/06T19:48:00" }
atlas:vault:{vId}   -> { id, name, createdAt, tree: { ... } }
atlas:file:{fId}    -> { content }
```

## Types

```ts
type Vault = {
  id: string;
  name: string;
  createdAt: string;
  tree: Tree;
};

type Tree = {
  rootFolderIds: string[];
  rootFileIds: string[];
  folders: Record<string, {
    id: string; name: string; parentFolderId: string | null;
    childFolderIds: string[]; childFileIds: string[];
  }>;
  files: Record<string, {
    id: string; name: string; type: "note" | "canvas";
    folderId: string | null; createdAt: string; updatedAt: string;
  }>;
};
```

## Example

```json
// atlas:meta
{ 
  "vaultIds": ["v1"], 
  "lastOpenedVaultId": "v1",
  "lastLogin": "2026:10:06T19:48:00"
}

// atlas:vault:v1
{
  "id": "v1", 
  "name": "My Vault", 
  "createdAt": "2026-09-29T10:00:00Z",
  "tree": {
    "rootFolderIds": ["f1"],
    "rootFileIds": ["a2"],
    "folders": {
      "f1": { 
        "id": "f1", 
        "name": "Work", 
        "parentFolderId": null,
        "childFolderIds": [], 
        "childFileIds": ["a1"] 
        }
    },
    "files": {
      "a1": { 
        "id": "a1", 
        "name": "Meeting notes", 
        "type": "note", 
        "folderId": "f1",
        "createdAt": "2026-09-29T10:05:00Z", 
        "updatedAt": "2026-09-29T10:20:00Z" 
      },
      "a2": { 
        "id": "a2",
        "name": "Sketch", 
        "type": "canvas", 
        "folderId": null,
        "createdAt": "2026-09-29T10:10:00Z", 
        "updatedAt": "2026-09-29T10:10:00Z" 
      }
    }
  }
}

// atlas:file:a1
{ "content": { /* shape depends on type */ } }
```

## Which write touches what

| Action | Keys written |
|---|---|
| Typing in a note | `atlas:file:{id}` (debounced) |
| Rename, move, create | `atlas:vault:{vId}` (plus `atlas:file:{id}` when creating) |
| Delete folder | remove descendant `atlas:file:*` keys, then update `atlas:vault:{vId}` |
| Delete vault | remove `atlas:vault:{vId}` and its `atlas:file:*` keys, then update `atlas:meta` |

## Rationale

### Why split layout from content

Layout is small and changes when users organise. Content is large and changes on every keystroke. Keeping them apart means typing in a note rewrites only that note's key, and renaming or moving items never touches note content. It also keeps us further from localStorage's ~5 MB limit.

### Why the tree lives inside the vault record

It keeps vault identity and structure in one atomic write, so the two can't drift out of sync. It also means one read to load a vault and its sidebar, and a self-contained unit for export and import.

## Trade-offs

- Any structure change re-serialises the whole vault record. This is fine for small to medium vaults but gets costly with thousands of files.
- Listing vaults (a vault picker) requires parsing each vault's tree.
- A failed or corrupt write could affect both the vault's name and its structure.

## Design decisions that keep this flexible

- IDs use `crypto.randomUUID()`, matching the server schema, so anonymous vaults can be uploaded on signup with IDs intact.
- All access goes through a storage adapter (`getVault`, `saveVault`, `getFile`, `saveFile`, and so on), so we can swap in IndexedDB or the API later without touching the rest of the app.
- Handle `QuotaExceededError` and tell the user their storage is full, ideally with an "export vault" option.
- Warn anonymous users that clearing site data deletes their vaults, and offer export.

## Open questions

1. What vault size do we expect (number of files) at the high end for anonymous users?
2. Will canvases hold images or large data? If so, should we start on IndexedDB (e.g. Dexie) instead of localStorage?
3. Do we want a vault picker screen? If so, do we cache vault names in `atlas:meta` or accept the parse cost?