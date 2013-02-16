## Examples
You can see examples in the tests project but the API is simple to use:

```c#
var giantBomb = new GiantBombRestClient("your token");

var game = giantBomb.GetGame(id);
```

You can unit test by programming against the interface and injecting the dependency:

```c#
public class MyClass {
    public MyClass() {
        GiantBomb = new GiantBombRestClient(apiKey);
    }

    public MyClass(IGiantBombRestClient giantBomb) {
        GiantBomb = giantBomb;
    }

    protected IGiantBombRestClient GiantBomb { get; private set; }
}
```

You can use any DI framework of your choice.

## Filtering

The new API v2 supports filtering on list resources. With GBC#, you can add filtering like this:

```cs
var filters = new Dictionary<string, object>() {
  {"id", 556}
};

return gbClient.GetReleases(filter: filters);
```

The API also supports multiple values for certain fields, like ID, separated by `|` (pipes):

```cs
var ids = new string[] { 667.ToString(), 332.ToString() };

var filters = new Dictionary<string, object>() {
  {"id", String.Join("|", ids)}
};

return gbClient.GetReleases(filter: filters);
```

## Contributing
I using this project in [Keep Track of My Games](http://keeptrackofmygames.com/) but will only actively add features I actually use. So, I'm opening this up to everyone to play with and extend.

If you pull down the project and try to run the tests you will get an error about a file not being found. In order to keep API keys private, my `gitignore` will ignore any file with the extension "private".

To get the tests working, [sign up for a GiantBomb API key](http://api.giantbomb.com/) and add a new file in the `Tests/Support` folder (physically, not in Visual Studio) called `api_token.private` and simply paste your API key into it.

### Workflow
**Required reading:** I use [the workflow explained by ReinH](http://reinh.com/blog/2009/03/02/a-git-workflow-for-agile-teams.html).

It's fairly straightforward:
1. Create a new issue with your feature or bug (in your fork unless you're a collaborator on this)
2. Create a new branch locally `git checkout -b issue#-small-description`
 - Branch should be the issue # first, then a description
 - If a bug, `bug-issue#-description`
3. Make your changes and commits, pull from me often!
4. Rebase against GitHub, `git rebase -i origin/master`
5. Squash any commits together
6. Commit with a descriptive title, `[Closes #1] Add genre resource` or `[Fixes #2] BUGFIX: Fix games date parsing`
7. Merge with your master and push to your fork, send me a pull request!

Everything is explained in the article above.

### Architecture
The API uses a simple architecture where every resource (plural includes both List and Single resources) has its own `partial` class file (i.e. `Games.cs`, `Platforms.cs`). The base code is in `Core.cs`.

You can implement common functions like getting lists using the protected `GetListResource` or `GetSingleResource` functions. See my existing code for my conventions.

### Conventions
Try to match my conventions, I won't accept any pull requests that end up formatting every file. If you want to propose a new architectural change or convention, create an Issue and we'll discuss it. I'm definitely open to it, but I want those commits to be separated from added logic/resources.