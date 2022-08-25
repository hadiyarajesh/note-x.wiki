Following are the methods that should be available for entities

`Notes`

```kotlin
fun createNote(note: Note): Long
fun updateNote(note: Note): Long
fun deleteNote(note: Note)
fun deleteNoteById(noteId: Long)
fun getNoteById(noteId: Long): Note
fun getAllNotes(): PagingData<Note>
fun getAllNotesByFolderId(folderId: Long): PagingData<Note>
```

`Reminders`

```kotlin
fun createReminder(reminder: Reminder): Long
fun updateReminder(reminder: Reminder): Long
fun deleteReminder(reminder: Reminder)
fun deleteReminderById(reminderId: Long)
fun getReminderById(reminderId: Long): Reminder
fun getAllReminders(): PagingData<Reminder>
fun getAllRemindersByFolderId(folderId: Long): PagingData<Reminder>
```

`Folders` (Same set of methods for both `NoteFolder` and `ReminderFolder`)

```kotlin
fun createFolder(noteFolder: NoteFolder): Long
fun updateFolder(noteFolder: NoteFolder): Long
fun addNoteToFolder(note: Note): Long
fun addNoteByIdToFolder(noteId: Long): Long
fun deleteNoteFromFolder(note: Note): Long
fun deleteNoteByIdFromFolder(noteId: Long): Long
fun deleteFolderById(folder: NoteFolder)
fun deleteFolderById(folderId: Long)
fun getNoteFolder(): NoteFolder
fun getAllNoteFolders(): PagingData<NoteFolder>
```