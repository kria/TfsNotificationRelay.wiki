# Notification formatting

These are the available placeholders for the different format strings of the `<text>` element in the [config file][0].

[0]: https://github.com/kria/TfsNotificationRelay/blob/master/TfsNotificationRelay/app.config

### pushFormat

Parameter                   | Description
----------------------------|-------------
*{userName}*                | Username of the pusher
*{displayName}*             | Display name of the pusher
*{pushed}*                  | Value of `pushed` or `forcePushed`, depending on type of push
*{repoUri}*                 | URL of the Git repository that was pushed to
*{repoName}*                | Name of the Git repository that was pushed to
*{projectName}*             | Name of team project that was pushed to

### commitFormat

Parameter                   | Description
----------------------------|-------------
*{action}*                  | Value of `commit` or `refPointer` (if just a ref update instead of a new commit)
*{commitUri}*               | URL of the commit
*{commitId}*                | Hex string of the commit sha1, truncated according to `settings.hashLength`

### buildFormat

Parameter                   | Description
----------------------------|-------------
*{teamProjectCollection}*   | Name of the team project collection
*{projectName}*             | Name of the team project
*{buildDefinition}*         | Name of the build definition
*{buildStatus}*             | Build status
*{buildUrl}*                | Build URL
*{buildNumber}*             | Build number
*{buildReason}*             | Build reason
*{userName}*                | Username of the user who requested the build
*{displayName}*             | Display name of the user who requested the build
*{startTime}*               | Start time of the build
*{finishTime}*              | Finish time of the build
*{buildDuration}*           | Duration of the build formatted according to `timeSpanFormat`
*{dropLocation}*            | Path to the drop location

### projectCreatedFormat

Parameter                   | Description
----------------------------|-------------
*{teamProjectCollection}*   | Name of the team project collection
*{projectUrl}*              | URL of the team project
*{projectName}*             | Name of team project

### projectDeletedFormat

Parameter                   | Description
----------------------------|-------------
*{teamProjectCollection}*   | Name of team project collection
*{projectUri}*              | URI of the team project (not an URL)
*{projectName}*             | Name of the team project

### checkinFormat

Parameter                   | Description
----------------------------|-------------
*{teamProjectCollection}*   | Name of the team project collection
*{displayName}*             | Display name of the user who checked in
*{changesetUrl}*            | Changeset URL
*{changesetId}*             | Changeset ID
*{comment}*                 | Changeset comment
*{userName}*                | Username of the user who checked in
*{projectLinks}*            | A comma-separated list of projects formatted according to `projectLinkFormat`

### projectLinkFormat

Parameter                   | Description
----------------------------|-------------
*{projectUrl}*              | URL of the team project
*{projectName}*             | Name of the team project

### workItemchangedFormat

Parameter                   | Description
----------------------------|-------------
*{teamProjectCollection}*   | Name of the team project collection
*{displayName}*             | Display name of the user who modified the work item
*{projectName}*             | Name of the team project
*{wiUrl}*                   | Work item URL
*{wiType}*                  | Work item type
*{wiId}*                    | Work item ID
*{wiTitle}*                 | Work item title
*{isStateChanged}*          | true/false
*{isAssignmentChanged}*     | true/false
*{assignedTo}*              | Name of user the work item is assigned to
*{state}*                   | Work item state
*{userName}*                | Username of the user who modified the work item
*{action}*                  | Value of `created` or `updated`

### pullRequestCreatedFormat

Parameter                   | Description
----------------------------|-------------
*{teamProjectCollection}*   | Name of the team project collection
*{displayName}*             | Display name of the user who created the pull request
*{projectName}*             | Name of the team project
*{repoUri}*                 | URL of the Git repository
*{repoName}*                | Name of the Git repository
*{prId}*                    | Pull request ID
*{prUrl}*                   | Pull request URL
*{prTitle}*                 | Pull request title
*{userName}*                | Username of the user who created the pull request

### pullRequestStatusUpdateFormat

Parameter                   | Description
----------------------------|-------------
*{teamProjectCollection}*   | Name of the team project collection
*{status}*                  | Pull request status
*{displayName}*             | Display name of the user who updated the pull request
*{projectName}*             | Name of the team project
*{repoUri}*                 | URL of the Git repository
*{repoName}*                | Name of the Git repository
*{prId}*                    | Pull request ID
*{prUrl}*                   | Pull request URL
*{prTitle}*                 | Pull request title
*{userName}*                | Username of the user who updated the pull request
*{action}*                  | Value of `abandoned`, `reactivated` or `completed`

### pullRequestReviewerVoteFormat

Parameter                   | Description
----------------------------|-------------
*{teamProjectCollection}*   | Name of the team project collection
*{vote}*                    | Numerical value of vote
*{displayName}*             | Display name of the user who voted on the pull request
*{projectName}*             | Name of the team project
*{repoUri}*                 | URL of the Git repository
*{repoName}*                | Name of the Git repository
*{prId}*                    | Pull request ID
*{prUrl}*                   | Pull request URL
*{prTitle}*                 | Pull request title
*{userName}*                | Username of the user who voted on the pull request
*{action}*                  | Value of `voteRejected`, `voteRescinded` or `voteApproved`

