## Branching Strategy
There is a development stage and production stage for Airbnb-regulation project (CodeName: PolicyScout). We plan to maintain two official branches for this project:
 * development
 * main

The deployment target for `development` branch is the development stage and the deployment target of `main` branch is the production stage. We will take do manual release deployments from `development` to `main` branch using github tags marking each release with release notes.

Developers will create their own feature branches and merge them in development after raising the pull request.