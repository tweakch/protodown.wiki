### Initialize
```
$ protodown init
> Initialized empty repository.
```

By default `protodown init` creates two files in your current directory:
#### The `protodown.md` file

```markdown
# protodown
## UC0
Hello world!
```
#### The `protodown.config` file
> `protodown` will initialize your config file with valid python, JSON and XML.
You can choose which format suits your needs.
Under the hood, everything is python.

```markdown
# protodown.config
This is the default protodown.config file.

## python
start:"protodown.md"
solutions: {
  "core": "https://www.github.com/tweakch/protodown/blob/master/SOLUTIONS.md"
}

## json
{
  "start": "protodown.md",
  "solutions": [
    {
      "core": "https://www.github.com/tweakch/protodown/blob/master/SOLUTIONS.md"
    }
  ]
}

## xml
<?xml version="1.0" encoding="UTF-8"?>
<protodown>
  <start>protodown.md</start>
  <solutions>
    <element>
      <core>https://www.github.com/tweakch/protodown/blob/master/SOLUTIONS.md</core>
    </element>
  </solutions>
</protodown>
---
```
> To keep this README simple enough, we will use JSON as the format of our `protodown.config` file from now on.

```json
# protodown.config
{
  "start": "protodown.md",
  "solutions": [
    {
      "core": "https://www.github.com/tweakch/protodown/blob/master/SOLUTIONS.md"
    }
  ]
}
---
```