Welcome to the zeta wiki!

Build: `dotnet build`

Test: `dotnet test`

## Release Process

* `nbgv prepare-release beta`
* push new `release/v*.*` branch
  * Also push `main`
* .NET 6 workflow is triggered
  * This will create a draft release with the version number
* Update draft release:
  * Set Target to release branch
  * Set Prerelease
* Publish Release
  * This will trigger NuGet Release workflow