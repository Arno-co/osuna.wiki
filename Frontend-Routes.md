# Frontend Routes
Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
The following routes, defined in App, will render components between NavBar and Footer.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup` 
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
  * `ProjectIndex`
  * `ProjectIndexItem`
  * `TaskIndex`
  * `TaskIndexItem`
* `/projects/new`
  * `ProjectForm`
* `/projects/:projectId`
  * `ProjectShow`
* `/projects/:projectId/edit`
  * `ProjectForm`
* `/tasks/new`
  * `TaskForm`
* `/tasks/:taskId`
  * `TaskShow`
* `/tasks/:taskId/edit`
  * `TaskForm`