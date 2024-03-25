# Exporting Assets from the Library

Exporting assets from the library is done using the `export` subcommand.

The command supports a whole bunch of configuration options that are listed 
further below. 

The most basic form looks like this and just performs a plain export of all
assets into the target directory, without a specific structure or other
configuration options:

```shell
$ apple-photos-export [library_path] export [output_path]
````

## Configuration options

The export command supports different configuration options such as output 
structures which are listed below:

| Short | Long                           | Description                                         |
| ----- | ------------------------------ | --------------------------------------------------- |
| `-a`  | `--album`                      | Group assets by album                               |
| `-m`  | `--by-year-month`              | Group assets by year/month                          |
| `-M`  | `--by-year-month-album`        | Group assets by year/month/album                    |
| `-i`  | `--include-albums`             | Include assets in the albums matching the given ids |
| `-e`  | `--exclude-albums`             | Exclude assets in the albums matching the given ids |
| `-H`  | `--include-hidden`             | Include hidden assets                               |
| `-r`  | `--restore-original-filenames` | Restore original filenames                          |
| `-f`  | `--flatten-albums`             | Flatten album structure                             |
| `-d`  | `--dry-run`                    | Dry run                                             |

## Example commands

Here's a collection of useful export configurations:

> [!IMPORTANT]
> Remember to test the different configuration options using the `-d` flag (dry-run) before running any actual exports!

### Backup

- Exports everything, including hidden assets
- Restores the original filenames used when importing the assets to the library
- Groups the assets in a `Year/Month/Album` structure

```shell
$ apple-photos-export [library_path] export [output_path] -MHr
```

### Export hidden files only

- Uses the `-i` flag without any values to no include any assets by default
- Includes all hidden assets using the `-H` flag

```shell
$ apple-photos-export [library_path] export [output_path] -i -H
```