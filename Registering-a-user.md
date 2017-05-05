A user must have:

* A name
* An email
* A role
* A password
* Users not part of the `Admin` role, must also belong to a Club.

**Available roles**

| Role           | Description                                                               |
|:---------------|:--------------------------------------------------------------------------|
| 1. Admin       | _(Can create tournaments. Self register via the `/register` panel)_       |
| 3. Secretariat | _(Must be created by an Organizer or Admin)_                              |
| 4. Club        | _(Can add teams to tournaments. Self register via the `/register` panel)_ |
| 5. User        | _(temporary, this role might be removed in the future)_                   |

In the `/register` panel, you can only register a user with either the `Club` role or the `Organizer` role. If you require any other type of role, you will need to talk to someone with higher privileges to set this up for you.
