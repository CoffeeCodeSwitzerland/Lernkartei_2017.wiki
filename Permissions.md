## Derive-Permissions
Denotes an extension of the standard permissions and thus contains the following authorizations:
• Upload the local to the original DMO is allowed
• The uploaded clones are displayed as a new stack in the original DMO.

## Teamwork-Permissions
Teamwork permission is designed to allow groups to work together on a stack. It is, in turn, an extension of the Derive authorization and thus contains all standard permissions, all the Derive rights as well as the following rights:
• Upload the local clone to the original Datamanagement object as well as integrate into the existing stack.
• Merge is always allowed with an existing Internet connection, the only restriction is the Lock system below.
• If another merge operation (from another user) is already running on the same stack at the time when a merge operation is started, the newly started merge process is aborted and the user is asked to do so later (When the first merge process is complete).

## Standard-Permissions
Identifies the permissions that each user automatically receives on each Datamanagement object. The following elements are included:
• Read all DMOs
• Download permissions -> A clone of a strange stack is created and stored in the database
• Clones can only be synchronized with their own DMO
