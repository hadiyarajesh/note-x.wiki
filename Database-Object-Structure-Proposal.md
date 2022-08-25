```kotlin
enum class Color {
White, Black, Red, Greed, Yellow, Purpule,...
}
```
```kotlin
Object: Note {
     noteId: Long,
     title: String?,
     content: String,
     folderId: Long?,
     archived: Boolean,
     archivedOn: Instant?,
     color: Color?,
     createdOn: Instant,
     updatedOn: Instant,
}
```

```kotlin
Object: Reminder {
     reminderId: Long,
     message: String,
     datetime: Instant,
     repeat: String, ["None", "Daily", "Weekly", "Monthly", "Yearly"]
     repeatUntil: String, ["Forever", "Until a particular date", "For a number of events"]
     repeatUntilDate: Instant,
     repeatUntilNumberOfEvents: Int,
     repeatedEventCounts: Int,
     cancelled: Boolean,
     cancelledOn: Instant,
     completed: Boolean,
     completedOn: Instant,
     folderId: Long?,
     color: Color,
     createdOn: Instant,
     updatedOn: Instant
}
```

```kotlin
Object: NoteFolder {
    folderId: Long,
    name: String,
    description: String,
    notes: List<Note>,
    color: Color,
    createdOn : Instant,
    updatedOn : Instant
}
```

```kotlin
Object: ReminderFolder {
    folderId: Long,
    name: String,
    description: String,
    reminders: List<Reminder>,
    color: Color,
    createdOn : Instant,
    updatedOn : Instant
}
```