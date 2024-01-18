# Presentation

This wiki lets you understand how to create a plugin using this template.

## Features

### Build

The [Template](https://github.com/Distractic/LethalCompanyTemplate/tree/main/Template) project is the plugin. It can be built to test it locally or publish it on Thunderstore.

- Only create a DLL of the plugin to test locally.
- Create a Thunderstore package to publish on Thunderstore.
- Move the plugin and start the game automatically to test it on your computer.

### Test

The [Test](https://github.com/Distractic/LethalCompanyTemplate/tree/main/Test) project in the solution allows you to test your plugin.

- Test the plugin part that is unrelated to the game engine.

### Publish

The publication is done automatically when a new release is created on GitHub through the [CI/CD](#cicd).

- Use the [thunderstore.toml](https://github.com/Distractic/LethalCompanyTemplate/blob/main/thunderstore.toml) file to configure the publication.
- Use the [Thunderstore client](https://github.com/thunderstore-io/thunderstore-cli).

### CI/CD

We're using [GitHub Actions](https://docs.github.com/en/actions) to build, test and publish the plugin.

- Build each branch created to check if the plugin is valid.
- Start [Test](#test) execution when the build is successful.
- Start [Publish](#publish) execution when a new release on GitHub is created.
