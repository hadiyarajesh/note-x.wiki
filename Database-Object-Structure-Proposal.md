`Object : Note {` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `noteId : Long,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `title : String,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `content : String,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `folderId : Long?,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `archived : Boolean,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `archivedOn : Instant,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `color : Int,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `createdOn : Instant,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `updatedOn : Instant,` <br>
`}` <br>
 <br>
`Object : Reminder {` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `reminderId : Long,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `message : String,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `datetime : Instant,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `repeat : String, ["None", "Daily", "Weekly", "Monthly", "Yearly"]` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `repeatUntil: String, ["Forever", "Until a particular date", "For a number of events"]` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `repeatUntilDate : Instant,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `repeatUntilNumberOfEvents : Int,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `repeatedEventCounts : Int,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `cancelled : Boolean,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `cancelledOn : Instant,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `completed : Boolean,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `completedOn : Instant,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `color : Int,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `createdOn : Instant,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `updatedOn : Instant` <br>
`}`
 <br>
 <br>
`Object : NotesFolder {` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `folderId : Long,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `title : String,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `description : String,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `notesIdList : ArrayList<Long>,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `archived : Boolean,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `archivedOn : Instant,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `color : Int,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `createdOn : Instant,` <br>
&nbsp;&nbsp;&nbsp;&nbsp; `updatedOn : Instant,` <br>
`}` <br>