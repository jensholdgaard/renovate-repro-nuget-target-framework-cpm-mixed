# Renovate reproduction: NuGet Central Package Management with a .NET Framework project

Reproduction for [renovatebot/renovate discussion #48032](https://github.com/renovatebot/renovate/discussions/48032) and [renovatebot/renovate#48737](https://github.com/renovatebot/renovate/pull/48737). See also the [other reproductions](https://github.com/renovatebot/renovate/pull/48737) linked from the PR.

`Directory.Packages.props` ([Central Package Management](https://learn.microsoft.com/nuget/consume-packages/central-package-management)) is used by a `net10.0` project (`src/Api`) and a `net48` project (`src/Legacy`). `renovate.json` sets `constraintsFiltering: strict` for NuGet.

## Expected behavior

Renovate only filters by target framework when every project using a file targets .NET 5 or later, or .NET Core. `src/Legacy` targets .NET Framework, so no target framework constraint is detected for `Directory.Packages.props`, and nothing is filtered:

| Package | Expected updates |
| --- | --- |
| `Microsoft.AspNetCore.OpenApi` | Latest `10.0.x` and latest `11.x` |
| `Microsoft.Extensions.Logging` | Latest `10.0.x` and latest `11.x` |

This shows the cautious fallback, not a fix: Renovate doesn't guess a target framework when the projects don't all target modern .NET.
