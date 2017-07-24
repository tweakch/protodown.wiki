### Configure
To configure your prototype, use the `config` command.

```
$ protodown config language "csharp"
> C#
```

This adds a language section to your `protodown.config` file. (The default language is "markdown").

```json
# protodown.config
{
  "start": "protodown.md",
  "solutions": [
    {
      "core": "https://www.github.com/tweakch/protodown/blob/master/SOLUTIONS.md"
    }
  ],
  "language": "csharp"
}
```