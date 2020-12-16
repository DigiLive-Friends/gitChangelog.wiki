There quite a lot of options which can be configured to fit the generated
changelog to your needs. Some of them can be set directly because they're public
properties, but others need to be set by using methods.

## GitChangelog Options

### Properties

Keep in mind the values you set will not be validated. Setting an invalid value
can lead to unexpected results!

| Name        | Default Value | Description                                                                                                                                                                   |
| :---------- | :------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| gitPath     | null          | If set to a valid repository path, the script will fetch commit data from this repository.<br>Leave null to use the current folder.                                           |

### Setting options by method

Below options can be set by invoking
method [GitChangelog::setOptions($name, $value)](https://github.com/DigiLive/gitChangelog/wiki/4-Public-Methods#setoptionsname-value--null-void)
.

| Name                | Default Value      | Description                                                                                                                                      |
| :------------------ | :----------------- | :----------------------------------------------------------------------------------------------------------------------------------------------- |
| logHeader           | 'Changelog'        | First string of the generated changelog.                                                                                                         |
| headTagName         | 'Upcoming changes' | Name of the HEAD revision (Implies unreleased commits).                                                                                          |
| headTagDate         |  'Undetermined'    | Date of head revision (Implies date of next release).                                                                                            |
| noChangesMessage    | 'No changes.'      | Message to show when there are no commit titles to list for a tag.                                                                               |
| addHashes           | true               | True includes commit hashes to the listed titles.                                                                                                |
| includeMergeCommits | false              | True includes merge commits in the title lists.                                                                                                  |
| tagOrderBy          | 'creatordate'      | Specify on which field the fetched tags have to be ordered.<br>See the [Git manual](https://git-scm.com/docs/git-for-each-ref) for valid values. |
| tagOrderDesc        | true               | True to sort the tags in descending order.                                                                                                       |
| titleOrder          | 'ASC'              | Set to 'ASC' or 'DESC' to sort the titles in resp. ascending/descending order.                                                                   |

### Define a Tag Range

To define the range of tags to be included into the changelog, two methods are
available: [GitChangelog::setFromTag($tag)](https://github.com/DigiLive/gitChangelog/wiki/4-Public-Methods#setfromtagtag--null-void)
and [GitChangelog::setToTag($tag)](https://github.com/DigiLive/gitChangelog/wiki/4-Public-Methods#settotagtag--null-void)
.

Both of them expect the same arguments: A tag name that must exist in the
repository!
When omitting the argument or setting it to `null`, the "from Tag" is considered
to be the oldest tag. The "to Tag" is considered to be the HEAD revision.

Although the HEAD revision isn't really tagged, it represents upcoming changes
to be listed in your changelog.

### Label Filtering

Labels are considered to be the first word of a commit title.

E.g. `commit 7d5e45a: Fix issue #54` where the word Fix represents a label.

If you set labels, all commits which don't contain any of these labels, are
filtered out of the result.

#### Setting labels

Labels can be set by invoking
method [GitChangeLog::setLabels(...$labels)](https://github.com/DigiLive/gitChangelog/wiki/4-Public-Methods#setlabelslabels-void)
.

This method will override all labels which where set before. Each argument you
pass represents a label to be set.

E.g. `$changelog->setLabels('Fix', 'Add')` makes the generator only list commits
which title starts with those words.

You can do the same by passing an array of labels as an argument if you use the
splat operator.

E.g. `$changelog->setLabels(...['Fix', 'Add'])`

### Adding labels

If you've set a bunch of labels before, and you want to add one or more labels,
you can invoke
method [GitChangeLog::addLabel(...$labels)](https://github.com/DigiLive/gitChangelog/wiki/4-Public-Methods##addlabellabels-void)
. Each argument you pass represents a label to be added. You can do the same by
passing an array of labels as an argument if you use the splat operator.

### Removing labels

If you've set a bunch of labels before, and you want to remove one or more of
these labels, you can invoke
method [GitChangeLog::removeLabel(...$labels)](https://github.com/DigiLive/gitChangelog/wiki/4-Public-Methods##removelabellabels-void)
. Each argument you pass represents a label to be removed. You can do the same
by passing an array of labels as an argument if you use the splat operator.

## Renderer Options

The library includes several renderers to generate a changelog. These renderers
introduce their own options for customizing their output.

### Markdown Renderer

| Name        | Default Value        | Description                                                                                                                                                                                                       |
| :---------- | :------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| formatTag   | '## {tag} ({date})'  | Format of tag strings.<br>{tag} is replaced by the tags found in the git log.<br>{date} is replaced by the corresponding tag date.                                                                                |
| formatTitle | '* {title} {hashes}' | Format of titles.<br>>{title} is replaced by commit titles.<br>{hashes} is replaced by the formatted commit hashes.                                                                                               |
| commitUrl   | null                 | Url to commit view of the remote repository.<br>If set, hashes of commit titles are converted into links which refer to the corresponding commit at the remote.<br>{hash} is replaced by the commits hash id.     |
| issueUrl    | null                 | Url to Issue tracker of the repository.<br>If set, issue references in commit titles are converted into links which refers to the corresponding issue at the tracker.<br>{issue} is replaced by the issue number. |

### Html Renderer

| Name      | Default Value | Description                                                                                                                                                                                                       |
| :-------- | :------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| commitUrl | null          | Url to commit view of the remote repository.<br>If set, hashes of commit titles are converted into links which refer to the corresponding commit at the remote.<br>{hash} is replaced by the commits hash id.     |
| issueUrl  | null          | Url to Issue tracker of the repository.<br>If set, issue references in commit titles are converted into links which refers to the corresponding issue at the tracker.<br>{issue} is replaced by the issue number. |
