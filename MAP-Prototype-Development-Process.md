## Methodology

We will follow a lightweight Kanban process aimed at iteratively delivering working code. Github _issues_ define independent, assignable development stories. Each story concludes with working code for that story merged into the [proto_dev branch](https://github.com/evomimic/map-proto1/tree/proto_dev).
* only working code should be merged into the proto_dev branch
* only code that implements prototype stories should be merged into the proto_dev branch (i.e., exploratory code should NOT be merged).

Stories are organized into [milestones](https://github.com/evomimic/map-proto1/milestones) and [projects](https://github.com/evomimic?tab=projects). There can be multiple _issues_ (stories) per _milestone_ and multiple _milestones_ per _project_.

## Github Branch Strategy

The `proto_dev` branch is the primary branch for the MAP prototype.
* it should always continue only working, reviewed code
* it should only contain code that directly supports the prototype stories -- i.e., exploratory work should not be integrated into the proto_dev branch

Each story (i.e., issue) should have its own branch (e.g., `issue4`). When you start working on a story:
1. fork a new branch for the story you are working on -- the name of the branch should simply be "issue" followed by the issue # of your story (e.g., `issue4`) 
1. you can commit your changes (at any time) to this story branch. 
1. When you have the story functionality implemented and tested and feel it is ready to be pulled into the `proto_dev` branch, make sure your latest changes have been committed to your story branch, then create a "pull request" for your changes
1. Once the pull_request has been reviewed and accepted, then the story branch should then be deleted (to keep from proliferating a bunch of branches).
 
## Story Lifecycle

Stories move through the following series of states:   
`New` -- the initial state for all new stories.   
`Backlog` -- stories are moved to this state they are accepted as a valid story.  
`Ready` -- stories are moved to this state once their definition is complete enough for a developer to begin working on that story.  
`In Progress` -- stories are moved to this state once they are assigned to a developer and moved into the current iteration.  
`In Review` -- once the assigned developer completes implementation and test of that story, has committed changes to the story branch created for that story, and requests review of that story (via a pull request on the proto_dev branch).  
`Done` -- once the review has been completed and the code has been merged onto the proto_dev branch.  