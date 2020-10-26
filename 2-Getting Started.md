# Installation

The preferred method is to install the library with [Composer](http://getcomposer.org/).

> composer require digilive/git-changelog:^1

Alternatively you can download the latest release from [Github](https://github.com/DigiLive/gitChangelog/releases).

# Example Use

```php
<?php

use DigiLive\GitChangeLog\GitChangeLog;

// Instantiate composer's auto loader.
require '/Path/To/vendor/autoload.php';

// Or include the library manually.
// require_once 'Path/To/GitChangeLog.php';

// Instantiate the library.
$changelog = new GitChangeLog();
// Build and save the changelog with all defaults.
$changelog->build();
$changelog->save('CHANGELOG.md');
```
