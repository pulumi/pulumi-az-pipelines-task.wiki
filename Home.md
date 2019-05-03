## Releasing a new version (for Pulumi employees)

- Navigate to the Azure DevOps organization https://dev.azure.com/pulumi.
- Navigate to the Releases page of the Pulumi Pipelines Task project.
- There is only one release pipeline for the project. Click **Create Release**:

![Screenshot_2019-05-01 Releases - Pipelines](https://user-images.githubusercontent.com/1466314/57033378-a1648f80-6c01-11e9-9069-402ab30be7f0.png)

- Select the **Publish VSIX** stage and enter a brief description to describe what is included in this release.
- Select the artifact that you would like to publish to the marketplace. The artifact you choose must replace the currently available extension with a higher version.
  - The artifact is simply a folder containing the VSIX that was built during a `master` branch build.
- Then, click the **Create** button.
- Once the release is created, you will have to give it approval to start the deployment process.

Click on the newly created release (its name is usually of the format Release-x, where 'x' is a number).
  - You should also see the Deploy button when you hover over the Publish VSIX stage.

![Screenshot_2019-05-01 Releases - Pipelines(1)](https://user-images.githubusercontent.com/1466314/57033695-69aa1780-6c02-11e9-9e4a-2818ff6013a7.png)

Then click on the **Publish VSIX** stage, which will be waiting for your approval.

![Screenshot_2019-05-01 Publish Pulumi Task Extension - Release-3 - Pipelines](https://user-images.githubusercontent.com/1466314/57033674-631ba000-6c02-11e9-9a06-2d7ca944ce4e.png)

Now you should see the **Deploy** button.

![Screenshot_2019-05-01 Publish Pulumi Task Extension - Release-3 - Pipelines(1)](https://user-images.githubusercontent.com/1466314/57033677-64e56380-6c02-11e9-8379-49cb310d941a.png)

## Bump versions and commit

The Azure Pipelines build will automatically bump the version in order to generate the required artifact. However, we do commit/push the modified version numbers automatically at the time of this writing. The reason for this is, we don't end up publishing every single built artifact automatically either. We manually pick an artifact to be published through the Azure Pipelines' Release process.

When an artifact is published, its version number can then be reflected in the source as well. This activity can happen as soon as possible after publishing a version to the marketplace. It is not a prerequisite. It will be good to keep the version number in the source in-sync with what is in the marketplace.

Bump the version number to match the latest version in the marketplace in the following files:
- `vss-extension.json`
- `buildAndReleaseTask/task.json`

Commit the changes with `[skip ci]` at the end of your commit message. This will prevent Azure Pipelines from kicking off a build when you push up this change. For example, `git commit -am "Bumped version to 0.1.15. [skip ci]"`