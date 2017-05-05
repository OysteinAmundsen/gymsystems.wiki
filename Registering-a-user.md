In order to use the system from any other perspective than that of plain audience, you need a user. A user is defined to have the following properties:

* A name - _Used to identify your account._
* An email - _Used to communicate credentials and any changes to your account._
* A password - _**OBS!** We only store encrypted passwords. There is no way of retrieving your password in plaintext after it's created._
* [A role](#available-roles) - _Defines your privileges in the system_
* [A club](#clubs) - _Users not part of the `Admin` role, must also belong to a `Club`._

# Available roles

In the `/register` panel, you can only register a user with either the `Club` role or the `Organizer` role. If you require any other type of role, you will need to talk to someone with higher privileges to set this up for you.

### 1. Admin

An `Admin` user has total unrestricted access to the entire system. This user group cannot be registered. They must be created or upgraded by another admin.

### 2. Organizer

An `Organizer` **can create tournaments**, add/remove disciplines, divisions and teams and create a schedule for the tournament. But you can only edit your own tournaments. Others are visible, but editing is prohibited.

This user group can self register via the `/register` panel, or be created by another `Organizer` or `Admin`. Be aware that if another `Organizer` creates this type of user, they will only be able to register users to their own [club](#clubs)

### 3. Secretariat

These users are invited by an `Organizer`, and is intended to work beside the judges to insert scores into the system.

### 4. Club

A `Club` representative can **add/edit their own teams to tournaments.**. They will not be able to see any other team than those from the same `Club`. This user group is usually self registered via the `/register` panel.

# Clubs

A `Club` defines a users "home". For most users, they are only privileged to see data in the control panels connected to their own club.

`Club`s are created when a user is created, if the given club name does not previously exist. We use a loose typeahead component to help identify previously registered clubs. Just start to type in your club name, and suggestions will pop up if we find matching names in our database.