# User Account
## Log-in

***

# Groups
As a logged-in user, I want to create a group, so that others with similar interests can participate in events.
## Questions
* What information is shown on the group page?
  * Name, description, location, public/private, owner, members, and events
* Will the group creator have exclusive rights to make changes to a group?
  * Yes, the owner of a group will be the only one able to make changes to the group.
* Are all groups public and visible to anyone?
  * No. There are two types of groups; public and private. Any logged-in user can view and join a public group. Private groups are only visible to it's members and a logged-in user needs to request to join.
* Are public groups visible to anyone?
  * Yes, event o users that are not logged in.
* What routes should we use for group pages?
  * The following format: 'group/:group-name'
* How does the owner of a private group approve join requests?
  * There is a list of pending join requests with approve/reject buttons rendered on the group and visible only to the owner.

***

# User Profile
As a logged-in user, I want to have a profile page, so I and other can view information related to my account.
## Questions
* Placeholder