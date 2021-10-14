# Steps

1. Increment the version in `BugSplatDotNetStandard.csproj`
2. Add a commit with message `Release x.x.x`
3. Tag the commit `git tag x.x.x`
4. Push the commit and the related tags `git push && git push --tags`
5. Run a `Release` build
6. Sign into NuGet as support@bugsplat.com
7. Upload the file `bin/Release/BugSplatDotNetStandard.x.x.x.nupkg` to NuGet using the url of the raw README.md file from github
