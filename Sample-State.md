Sample State
* `/`
  * `Feed`
    * `DreamsIndexItem`
  * `NavBar`
    * `Dream Mode btn/Goal Mode btn/Profile`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/dreams`
  * `DreamsFeed`
    * `DreamsIndexItem`
* `/goals`
  * `GoalsFeed`
    * `DreamsIndexItem`
* `/users/:userId`
  * `User header`
  * `Create dream/goal btns`
  * `User Feed`
    * `DreamsIndexItem`
* `/dreams/:dreamId`
  * `DreamContainer`
  * `CommentsContainer`
  * `Likes`
* `/dreams/new`
  * `DreamForm (Modal?)`
* `/dreams/:dreamId/edit`
  * `DreamForm (Modal?)`
* `/dreams/:dreamId/comments`
  * `DreamHeader`
  * `CommentsForm`
* `/comments/:commentId/new (or /dreams/:dreamId/comments/:commentId/new)`
  * `CommentsForm`
* `/tags/:tagId`
  * `TagContainer`
    * `DreamsIndexItem`
