## GitChangelog

The library contains the following public methods which can always be invoked.

### __construct()

Invoked automatically when instantiating. It will fetch the repository's tags.

### addLabel(...$labels)

If you've set a bunch of labels before, and you want to add one or more labels,
you can invoke method `GitChangeLog::addLabel(...$labels)`.  
Each argument you pass represents a label to be added. You can do the same by
passing an array of labels as an argument if you use the splat operator.

### fetchCommitData($force = false): array

Invoke this method to fetch and/or get the repository's commit data. The method
returns an array containing the data as follows:

```php
[
    'Tag' => [
        'date'         => 'Tag Date',
        'uniqueTitles' => ['commitTitle1', ...],
        'hashes'       => ['commitHash1', ...]
    ]
];
```

The fist call to this method will fetch the data from the repository and cache
it. Subsequent calls will not overwrite the cached data unless the parameter is
set to `true`.

### fetchTags($force = false): array

Invoke this method to fetch all tags from the git repository. The method returns
and array containing the repository's tags. When the key of the first element is
`''`, it represents the HEAD revision of the repository.

The fist call to this method will fetch the data from the repository and cache
it. Subsequent calls will not overwrite the cached data unless the parameter is
set to `true`.

### get(bool $prepend = false): string

Get the content of the generated changelog.  
If the parameter is set to `true`, the changelog is appended by the content of
property `GitChangelog::$baseContent`.

### removeLabel(string ...$labels): void

Remove a label from the filter.  
Declare a value as parameter for each label you want to remove. You can also
pass an array of labels, using the splat operator.  
E.g. `...['label1', 'label2']`

### save(string $filePath): void

Save the generated changelog to a file.  
When property `GitChangelog::$baseContent`
is set, the content of the saved file consists of the generated changelog,
appended by the base content.

### setBaseContent(string $content): void

Set base content for the generated changelog.  
If a base content is set, this content is appended to the generated changelog.
If the argument resolves to a valid filepath, the contents of this file is used
as base content. Otherwise, the argument's value is considered to be the base
content.

### setFromTag($tag = null): void

Set the oldest git tag to include in the changelog. Omit or set to null to
include the oldest tag into the changelog.

### setLabels(...$labels): void

Set filter labels.  
This method clears the existing labels and adds the parameter values as the new
labels. Declare a value as parameter for each label you want to set. You can
also pass an array of labels, using the splat operator.
E.g. `...['label1', 'label2']`

### setOptions($name, $value = null): void

A single option can be set by passing the name and value as arguments for this
method.

Alternatively, multiple options can be set in a single call by passing an array
as the only argument. The array's key-value pairs represent an option name-value
pair.  
E.g. `['logHeader' => 'My Changelog', 'noChangesMessage' => 'All the same.']`

### setToTag($tag = null): void

Set the newest git tag to include in the changelog.  
Omit or set to '' or null to include the HEAD revision into the changelog.

## Renderers

### build(): void

Generate the changelog.
