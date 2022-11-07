## Methodology

We will follow a lightweight Kanban process aimed at iteratively delivering working code. Github _issues_ define independent, assignable development stories. Each story concludes with working code for that story merged into the [proto_dev branch](https://github.com/evomimic/map-proto1/tree/proto_dev).
* only working code should be merged into the proto_dev branch
* only code that implements prototype stories should be merged into the proto_dev branch (i.e., exploratory code should NOT be merged).

Stories are organized into [milestones](https://github.com/evomimic/map-proto1/milestones) and [projects](https://github.com/evomimic?tab=projects). There can be multiple _issues_ (stories) per _milestone_ and multiple _milestones_ per _project_.

## Story Lifecycle

Stories move through the following series of states:   
`New` -- the initial state for all new stories.   
`Backlog` -- stories are moved to this state they are accepted as a valid story.  
`Ready` -- stories are moved to this state once their definition is complete enough for a developer to begin working on that story.  
`In Progress` -- stories are moved to this state once they are assigned to a developer and moved into the current iteration.  
`In Review` -- once the assigned developer completes implementation and test of that story and requests review of that story (via a pull request).  
`Done` -- once the review has been completed and the code has been merged onto the proto_dev branch.  