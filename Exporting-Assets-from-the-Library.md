Exporting assets from the library is done using the `export` subcommand.

The command supports a whole bunch of configuration options that are listed 
further below. 

The most basic form looks like this and just performs a plain export of all
assets into the target directory, without a specific structure or other
configuration options:

```shell
$ apple-photos-export export [OPTIONS] <LIBRARY_PATH> <OUTPUT_DIR>
````

## Configuration options

The export command supports different configuration options. Use the `export --help` command to get a list of all
available options.

Find a list of the availble options in the current version below:

```
  -a, --by-album                       Group assets by album
  -m, --by-year-month                  Group assets by year/month
  -M, --by-year-month-album            Group assets by year/month/album
  -i, --include-albums [<INCLUDE>...]  Include assets in the albums matching the given ids
  -x, --exclude-albums <EXCLUDE>...    Exclude assets in the albums matching the given ids
  -H, --include-hidden                 Include hidden assets
      --must-be-hidden                 Assets must be hidden
  -r, --restore-original-filenames     Restore original filenames
  -f, --flatten-albums                 Flatten album structure
  -e, --include-edited                 Include edited versions of the assets if available
  -E, --only-edited                    Always export the edited version of an asset if available
  -d, --dry-run                        Dry run
  -h, --help                           Print help
```

## Example commands

Here's a collection of useful export configurations:

> [!IMPORTANT]
> Remember to test the different configuration options using the `-d` flag (dry-run) before running any actual exports!

### Full export

- Exports everything, including hidden assets
- Restores the original filenames used when importing the assets to the library
- Groups the assets in a `Year/Month/Album` structure
- Includes both the original and edited versions of each asset

```shell
$ apple-photos-export export <LIBRARY_PATH> <OUTPUT_DIR> -MHrfe
```

### Only include assets from a list of specific albums
- Exports all assets that _are_ part of any of the given albums (in this case `700` and `701`)
- Album IDs can be obtained via the `list-albums` command

```shell
$ apple-photos-export export <LIBRARY_PATH> <OUTPUT_DIR> -i 700 701
```

### Exclude all assets being in a list of specific albums
- Exports all assets that _are not_ part of any of the given albums (in this case `700` and `701`)
- Album IDs can be obtained via the `list-albums` command

```shell
$ apple-photos-export export <LIBRARY_PATH> <OUTPUT_DIR> -x 700 701
```

### Export hidden files only

- Exports all _hidden_ assets

```shell
$ apple-photos-export export [library_path] [output_path] --must-be-hidden
```