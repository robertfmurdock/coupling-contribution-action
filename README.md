# Coupling Contribution Action

A GitHub Action for submitting repository contributions to [Coupling](https://coupling.zegreatrob.com).


## Requirements

In order to use this Action, you must have:

- A Coupling Secret
- A Coupling Party ID (for the same party as the secret)
- A JSON containing contribution data

### JSON Contribution Data Specification

The contribution file is in a JSON formatted to a spec defined in the "digger" project.

[Digger Contribution Specification](https://github.com/robertfmurdock/ze-great-tools/blob/main/tools/digger-json/src/commonMain/kotlin/com/zegreatrob/tools/digger/json/ContributionDataJson.kt)

Any "Instant" in the specification is an ISO 8601 date-time. Any Duration is an ISO 8601 duration.

If you'd like to use the Digger Gradle Plugin to generate the JSON, see [Digger Plugin](https://github.com/robertfmurdock/ze-great-tools/tree/main/tools/digger-plugin).

## Usage

```yaml
      - uses: robertfmurdock/coupling-contribution-action@v4
        with:
          coupling-secret: YOUR_COUPLING_SECRET
          party-id: YOUR_PARTY_ID
          save-contribution: ${{ github.ref == 'refs/heads/master' }}
          contribution-file: ./contribution.json
```

## Inputs

| Name                         | Description                                                                                                                                  | Default | Data Type                |
|------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|---------|--------------------------|
| coupling-secret              | A coupling secret for a party is required in order to update contributions.                                                                  | none    | string                   |
| party-id                     | The ID of the Coupling party the contribution will be saved to. Must be the same party as the coupling secret.                               | none    | string                   |
| contribution-file            | A JSON containing the contribution information                                                                                               | none    | path string              | 
| cli-type                     | CLI runtime type to use. Accepts "js" or "jvm"                                                                                               | js      | js / jvm                 |
| link                         | Optional link to include to relate to the contribution. If omitted, will link to commit in github.                                           | none    | hyperlink                |
| save-contribution            | When not `true`, runs as a dry run (see below). Useful on branches or pull requests that should not save contributions                       | true    | boolean                  |
| cycle-time                   | Optionally provided value for cycle time property.                                                                                           | none    | ISO-8601 duration string |
| cycle-time-from-first-commit | Should calculate cycle time by subtracting the current time from the first commit time                                                       | false   | boolean                  |

## Dry Run

When `save-contribution` is anything other than `true`, the action runs as a dry run. It prints the contribution file to the log, but it does not install the Coupling CLI, contact Coupling, or use `coupling-secret`. You can use this in contexts where the secret isn't available, such as pull requests from forks or Dependabot.

A dry run no longer checks connectivity to Coupling. If you want that check, run with `save-contribution: true`.

When `save-contribution` is `true` and `coupling-secret` is empty (for example, because a secret expression is unavailable), the action fails with a clear error before calling Coupling.
