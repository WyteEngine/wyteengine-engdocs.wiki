These are runtime defined commands including control syntax.

### `+goto <#label>`
Jump to the specified label.

e.g.
```
:"Hello！ I'm Novel!"
+goto #jump
:"This will not be executed!"

#jump
:"This will be executed!"
```

### `+gosub <#label>`
Call a sub routine of the specified label.
Back to use return command (see below)

### `+return`
Finish sub routine and back to the before location.

e.g.
```
:"I see you again!"
+gosub #sub
:"I said ABC!"
+end

#sub
    :ABC!
+return
```

### `+wait <time>`
Wait during the specified time.

e.g.
```
:"You again! You love me, don't you?"
+wait 5
:"Why didn't you say anything... :("
```

### `+end`
End the script.

例
```
:"Hello! My hon---"
+end
```

### `[sprite_tag]+debug [args...]`
A debug command to output any tags and arguments to unity console.

例
```
novel+debug foo, "bar"
```