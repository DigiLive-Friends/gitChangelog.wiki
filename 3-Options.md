There quite a lot of options which can be configured to fit the generated changelog to your needs.
Some of them can be set directly because they're public properties, but other need to be set by using methods.

# Properties

Keep in mind the values you set will not be validated. Setting an invalid value can lead to
unexpected results!

| Name          | Default Value            | Description                                                                                                                                                   |
| ------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| formatTag     | "## {tag} ({date})\n\n"  | A tag will be formatted according to this string.<br>{tag} is replaced by the tags found in the git log.<br>{date} is replaced by the corresponding tag date. |
| formatHashes  | '({hashes})'             | {hashes} is replaced by the concatenated hashes which belong to a commit subject.                                                                             |
| formatSubject | "* {subject} {hashes}\n" | A subject will be formatted according to this string.<br>{subject} is replaced by commit subjects.<br>{hashes} is replaced by the formatted hashes.           |
| baseFile      | null                     | If set to a valid file path, the generated content is prepended to the contents of this file.                                                                 |
| formatHash    | '{hash}'                 | Each commit hash will be formatted according to this string.<br>{hash} is replaced by the commit hash                                                         |
| gitPath       | null                     | If set to a valid repository path, the script will fetch commit data from this repository.<br>Leave null to use the current folder.                           |

# Setting options by method

Options can be set by invoking method `setOptions($name, $value)`.

A single option can be set by passing the name and a value as arguments for this method.

Alternatively, multiple options can be set in a single call by passing an array as the only argument.
The array's key-value pairs represent an option name-value pair.
E.g. `['logHeader' => 'My Changelog', 'noChangesMessage' => 'All the same.']`


| Name                | Default Value      | Description                                                                                                                                  |
| ------------------- | ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| logHeader           | "# Changelog\n\n"  |First string of the generated changelog.                                                                                                      |
| headSubject         | 'Upcoming changes' | Subject of the HEAD revision (Implies unreleased commits).                                                                                   |
| nextTagDate         |  'Undetermined'    |Date at head subject (Implies date of next release).                                                                                          |
| noChangesMessage    | 'No changes.'      |Message to show when there are no commit subjects to list for a tag.                                                                          |
| addHashes           | true               | True includes commit hashes to the listed subjects.                                                                                          |
| includeMergeCommits | false              | True includes merge commits in the subject lists.                                                                                            |
| tagOrderBy          | 'creatordate'      | Specify on which field the fetched tags have to be ordered.<br>See [Git manual](https://git-scm.com/docs/git-for-each-ref) for valid values. |
| tagOrderDesc        | true               | True to sort the tags in descending order.                                                                                                   |
| commitOrder         | 'ASC'              |Set to 'ASC' or 'DESC' to sort the subjects in resp. ascending/descending order.                                                              |

## Tags

To define which range of tags to include in the changelog, two methods are available:
`setFromTag($tag)` and `setToTag($tag)`.

Both of them expect the same arguments: A tag name that must exist in the repository!
When omitting the argument, the "from Tag" is considered to be the oldest tag. The "to Tag" is considered to be the 
HEAD revision.

Although HEAD isn't really a tag, it represents the HEAD revision of the repository.
A use case for this, is to list upcoming changes in your changelog.

## Labels

Labels are considered to be the first word of a commits subject.

E.g. `commit 7d5e45a: Fix issue #54` where the word Fix represents a label.

If defining labels for the generator, all commits which don't contain any of these labels, are filtered out of the 
result.

### Setting labels

Labels can be set by invoking the `setLAbels(...$labels)` method.
This method will override all labels which where set before with the labels which are passed as arguments to this 
method. Each argument you pass represents a label to be set.

E.g. `setLabels('Fix', 'Add')` makes the generator only list commits which subject starts with those words.

You can do the same by passing an array of labels as an argument if you use the splat operator.

E.g. `setLabels(...['Fix', 'Add'])`

### Adding labels

If you've set a bunch of labels before, and you want to add one or more labels, you can invoke method
`addLabel(...$labels)`. Each argument you pass represents a label to be added. You can do the same by passing an array 
of labels as an argument if you use the splat operator.

### Removing labels

If you've set a bunch of labels before, and you want to remove one or more of these labels, you can invoke method
`removeLabel(...$labels)`. Each argument you pass represents a label to be removed. You can do the same by passing an
array of labels as an argument if you use the splat operator.
