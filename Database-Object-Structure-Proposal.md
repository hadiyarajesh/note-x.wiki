```kotlin
Object : Note {
     noteId : Long,
     title : String,
     content : String,
     folderId : Long?,
     archived : Boolean,
     archivedOn : Instant,
     color : Int,
     createdOn : Instant,
     updatedOn : Instant,
}
```

```kotlin
Object : Reminder {
     reminderId : Long,
     message : String,
     datetime : Instant,
     repeat : String, ["None", "Daily", "Weekly", "Monthly", "Yearly"]
     repeatUntil: String, ["Forever", "Until a particular date", "For a number of events"]
     repeatUntilDate : Instant,
     repeatUntilNumberOfEvents : Int,
     repeatedEventCounts : Int,
     cancelled : Boolean,
     cancelledOn : Instant,
     completed : Boolean,
     completedOn : Instant,
     color : Int,
     createdOn : Instant,
     updatedOn : Instant
}
```

```kotlin
Object : NotesFolder {
    folderId : Long,
    title : String,
    description : String,
    notesIdList : List<Long>,
    color : Int,
    createdOn : Instant,
    updatedOn : Instant
}
```