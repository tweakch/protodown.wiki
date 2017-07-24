### Resolve
Now let's get to the fun part! Open `protodown.md` and change the description of "UC0" from --Hello World-- to *Download a file* (or anything else).  

```markdown
# protodown
## UC0
Download a file
```

Now use `protodown resolve` and let the magic happen.
```
$ protodown resolve
> Looking for UC0...
```

`protodown` will now open the file specified in the `start` section of your config file and look for the `## UC0` heading. If found, it will read its description.

```
$ protodown resolve
> Looking for UC0... ok
> Reading use case... ok.
> Looking for solutions...
```

It will then start looking for a solution of your use case, following the `solutions['core']` link in your `protodown.config` file.

```
$ protodown resolve
> Looking for UC0... ok
> Reading use case... ok.
> Looking for solutions... found 1 solution in "core" for csharp
```

Of course you can tell `protodown` where to look for solutions.

```shell
$ protodown config solutions /path/to/your/solutions.md
```

This will add a new entry to the solutions section of your `protodown.config` file:

```json
# protodown.config
{
  "start": "protodown.md",
  "solutions": [
    {
      "core": "https://www.github.com/tweakch/protodown/blob/master/SOLUTIONS.md"
    },
    {
      "custom": [
        "/path/to/your/solutions.md"
      ]
    }
  ],
  "language": "csharp"
}
```