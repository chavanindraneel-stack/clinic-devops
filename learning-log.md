Having no branching strategy means that there could be conflicts behind the scene in the salesforce environment with people writing over each other and the last update winning. Branch from 'main'.

Change sets might not tell the exact order of things happening after six months later.

Without a pipeline, everything with deployment would be random and have no real process. Pipeline would deploy a pull request from a branch.

IF SIT and production differ, it is hard to tell which one is the most updated.

It would be hard to tell who changed a particular field and why. setup audit logs might give answer on who but why is still missing.

What broke? 

remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: Review all repository rules at https://github.com/chavanindraneel-stack/clinic-devops/rules?ref=refs%2Fheads%2Fmain
remote: 
remote: - Changes must be made through a pull request.
