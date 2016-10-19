POST
Saves an event on the database

params:
- pid(String): Name of project repository

/event/<pid>
```
{
success: "True"
}
```

Accepts a JSON formatted POST content to be put directly onto de CivicStats database.

Suggested fields:
- Client
- Subevent
- Context (Relevant contextual step information)

