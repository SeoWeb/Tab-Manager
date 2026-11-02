# bookmark-mirror-sync Specification

## Purpose
TBD - created by archiving change fix-cross-context-data-loss. Update Purpose after archive.
## Requirements
### Requirement: Bookmark events are queued, not dropped
Bookmark-change events arriving while a bookmark sync is in progress SHALL be queued and drained after the in-progress sync completes, rather than discarded. The queue SHALL be bounded (a cap with coalescing of per-id events) so a pathological event burst cannot grow without limit.

#### Scenario: Event during sync is applied afterwards
- **WHEN** a bookmark is created while a full bookmark sync is running
- **THEN** after the sync completes, the queued event is processed and the corresponding entity appears

#### Scenario: Burst is coalesced
- **WHEN** many events for the same bookmark id arrive during one sync
- **THEN** the queue keeps only the latest state for that id

### Requirement: Feedback-loop suppression is exception-safe
While the extension is applying its own bookmark writes, bookmark-change events SHALL be suppressed using a flag managed with try/finally (or equivalent guaranteed restore) around the write operation. The flag MUST NOT be restored on a timer.

#### Scenario: No spurious sync after an extension write
- **WHEN** the extension creates a bookmark folder as part of mirroring and Chrome echoes the change
- **THEN** the echo is suppressed exactly for the duration of the write and no self-triggered full sync follows

#### Scenario: Failure restores the flag
- **WHEN** a bookmark write throws mid-operation
- **THEN** the suppression flag is restored by the finally block and subsequent user bookmark events are processed

### Requirement: Mirror sync is debounced with a trailing run
Rapid bookmark changes SHALL be debounced into a single partial sync that runs once after the changes settle (trailing-edge), regardless of how many individual events occurred.

#### Scenario: N rapid events cause one sync
- **WHEN** 20 bookmark events arrive within the debounce window
- **THEN** exactly one partial sync runs after the window closes

### Requirement: Entity matching uses bookmark folder IDs only
Matching between TabSpace projects/collections and bookmark folders SHALL use stored `bookmarkFolderId` references only. Display names MUST NOT be used to associate folders with entities. A folder whose ID is not referenced by any entity SHALL be reported/ignored, never auto-adopted by name.

#### Scenario: Duplicate folder names do not cross-link
- **WHEN** two bookmark folders share a title and a new project is created for one of them
- **THEN** only the folder created for (and referenced by ID from) that project is treated as its mirror

### Requirement: Deleted folders do not destroy local data
When a mirrored bookmark folder is missing from the Chrome bookmark tree, the corresponding local project/collection SHALL be marked as unmapped (mirror link cleared) and surfaced in the UI for the user to restore or confirm deletion — local entities SHALL NOT be deleted automatically. A re-created folder with the stored ID restores the mapping.

#### Scenario: Folder deletion leaves the project intact
- **WHEN** the user deletes a project's bookmark folder in Chrome
- **THEN** the project and its collections/links remain in TabSpace, marked as "bookmark mirror removed"

#### Scenario: Re-creating the folder restores the mirror
- **WHEN** a folder with the same stored ID appears again
- **THEN** the mapping is restored and the marker cleared

### Requirement: Listener lifecycle is correct
Bookmark event listeners SHALL be registered with stable references and removable: teardown MUST be able to actually remove previously registered listeners (no `.bind()`-created throwaway references in removal calls).

#### Scenario: Teardown removes listeners
- **WHEN** the bookmark sync service is destroyed and re-created (e.g. in tests or a background restart path)
- **THEN** the old listeners are removed and events are handled exactly once

### Requirement: Link deletion is idempotent
Deleting a TabSpace link SHALL remove its mirrored Chrome bookmark when it exists, and SHALL succeed silently when the mirrored bookmark no longer exists in the local bookmark tree. A missing bookmark MUST NOT be surfaced to the user as an error. The same idempotency SHALL apply to deleting a collection of mirrored bookmarks (tree deletion): a root that is already gone is treated as already-deleted, not as a failure.

#### Scenario: Mirror bookmark already vanished
- **WHEN** the user deletes a link whose stored bookmark id no longer exists in the Chrome bookmark tree
- **THEN** the link is removed from TabSpace state and no error toast is shown

#### Scenario: Orphan cleanup targets a vanished bookmark
- **WHEN** link sync detects a stored bookmark id is missing and cleans up the orphaned link by deleting it
- **THEN** the deletion succeeds silently and no error toast is shown

#### Scenario: Mirror bookmark still exists
- **WHEN** the user deletes a link whose mirrored bookmark still exists in the Chrome bookmark tree
- **THEN** the bookmark is removed and the link is deleted as before

#### Scenario: Tree root already gone
- **WHEN** a mirrored bookmark tree (collection root) is deleted and the root folder is already absent from the Chrome bookmark tree
- **THEN** the operation is treated as already-deleted and completes without an error toast

### Requirement: Device-local bookmark ids are never overwritten by pull or import
The cloud sync pull path and the import path SHALL NOT write bookmark ids into local link state. Bookmark ids are device-local: a value originating from another device (a pulled patch or an imported export file) MUST NOT overwrite this device's stored bookmark id. Pulled link data SHALL leave the local bookmark id untouched when a local link already exists, and SHALL set it to empty when creating a link; imports SHALL drop any bookmark id carried by the export so the mirror is re-established from this device's bookmark tree.

#### Scenario: Pull from another device preserves the local bookmark id
- **WHEN** a cloud sync pull applies a link patch that originated on another device onto an existing local link
- **THEN** the local link's stored bookmark id is unchanged

#### Scenario: Pull creates a link without a bookmark id
- **WHEN** a cloud sync pull creates a new local link from pulled data
- **THEN** the created link has no bookmark id until this device's own mirror logic assigns one

#### Scenario: Imported bookmark id is dropped
- **WHEN** the user imports an export file whose links carry bookmark ids from the exporting device
- **THEN** the imported links are stored without those bookmark ids and the mirror is re-established by this device's bookmark sync

### Requirement: Mirror move and delete operations are serialized per link
Bookmark mirror operations affecting the same link (moves of the mirrored bookmark and removals of the mirrored bookmark) SHALL be executed one at a time per link, in submission order, so overlapping operations cannot attempt to remove the same bookmark id twice. The local store update for a link deletion SHALL remain immediate and MUST NOT wait on the bookmark mirror work.

#### Scenario: Overlapping move and delete do not double-remove
- **WHEN** a cross-collection move of a link and a deletion of that link overlap in time
- **THEN** the mirrored bookmark operations run sequentially per link and the bookmark id is removed at most once

#### Scenario: Store deletion is not blocked by mirror work
- **WHEN** the user deletes a link and the mirrored bookmark removal is queued behind another operation for that link
- **THEN** the link disappears from the UI immediately while the mirror removal completes afterwards

