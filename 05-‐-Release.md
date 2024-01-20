# Automatic release

We're using [release-please](https://github.com/google-github-actions/release-please-action) to automatically detect the new version of your plugin according to the [commit message](https://github.com/googleapis/release-please#how-should-i-write-my-commits).

When a commit is pushed on the `main` branch, the [GitHub Action](https://github.com/Distractic/LethalCompanyTemplate/blob/main/.github/workflows/release.yml) will analyze the commit and if necessary, create a new Pull Request to prepare the publication of the next version.

>[!Important]
>If no new Pull Request is created, you can verify:
>- You have given the [authorization to GitHub Action](https://github.com/Distractic/LethalCompanyTemplate/wiki/02-%E2%80%90-Create-your-plugin#settings) to create it on the repository.
>- Your commit message doesn't follow the recommendation.

If you feel that the new version can be published, you can merge the Pull Request.

The [CHANGELOG.md](https://github.com/Distractic/LethalCompanyTemplate/blob/main/CHANGELOG.md) file will be updated automatically and a new tag and release will be created. 