# Release Process

Below is the outline for the process of releasing and deploying a new version of the Shopkeeper's Quiz API.

### 1. Create a release branch
Create a new branch with the format `release/x.x.x`. This will trigger the [release build Github Action](https://github.com/swilliams96/shopkeepers-quiz-api/actions/workflows/build_release.yml) which will build and tag a Docker image and push it to Github Container Registry.

Once this is complete the new image should be visible [here](https://github.com/swilliams96/shopkeepers-quiz-api/pkgs/container/shopkeepers-quiz-api).

### 2. Run the deployment workflow
Once the container image is built and tagged and pushed to Github Container Registry, we need to deploy it to the production environment. This can be done by manually dispatching the [production deployment Github Action](https://github.com/swilliams96/shopkeepers-quiz-api/actions/workflows/deploy.yml). This will require approval from [@swilliams96](https://github.com/swilliams96), and once approved the workflow will automatically SSH to the production environment server, pull the matching image and recreate the container.

## Hotfixes
If an issue is determined on the release build that needs to be fixed quickly and without any new changes from `master`, commits should be added directly to the release branch. This will automatically run the [release build Github Action](https://github.com/swilliams96/shopkeepers-quiz-api/actions/workflows/build_release.yml) from _step 1_ of the release process, incrementing the patch version number. This can then be deployed in the same way as the standard deployment process.