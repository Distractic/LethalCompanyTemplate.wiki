# Release

We're using [release-please](https://github.com/google-github-actions/release-please-action) to automatically detect the new version of your plugin according to the [commit message](https://github.com/googleapis/release-please#how-should-i-write-my-commits).

When a commit is pushed on the `main` branch, the [Release GitHub Action](https://github.com/Distractic/LethalCompanyTemplate/blob/main/.github/workflows/release.yml) will analyze the commit and if necessary, create a new Pull Request to prepare the publication of the next version.

>[!Note]
>If no new Pull Request is created, you can verify:
>- You have given the [authorization to GitHub Action](https://github.com/Distractic/LethalCompanyTemplate/wiki/02-%E2%80%90-Create-your-plugin#settings) to create it on the repository.
>- Your commit message doesn't follow the recommendation.

If you feel that the new version can be published, you can merge the Pull Request.

The [CHANGELOG.md](https://github.com/Distractic/LethalCompanyTemplate/blob/main/CHANGELOG.md) file will be updated automatically and a new tag and release will be created.

# Publish

>[!Important]
>In **Settings > Secrets and variables > Actions** you need to register a new secret with the name [THUNDERSTORE_AUTH_TOKEN](https://github.com/thunderstore-io/thunderstore-cli/wiki#authentication) to be able to publish on Thunderstore.

When a new release is created, the `publish` part of the [Release GitHub Action](https://github.com/Distractic/LethalCompanyTemplate/blob/main/.github/workflows/release.yml) will be triggered, and the plugin will be built and uploaded on Thunderstore