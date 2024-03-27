> [!NOTE]
> The following information has been gathered by reverse-engineering the
> `.photoslibrary` database-file. It is still WIP and not complete by any means.

## General Information

| Property | Description                             |
| -------- | --------------------------------------- |
| Path     | `<library_file>/database/Photos.sqlite` |
| Format   | SQlite3                                 |

## Tables

### General asset information

| Table     | Description                                      |
| --------- | ------------------------------------------------ |
| `ZASSETS` | General information about assets (photos/videos) |

#### Columns

| Column       | Type      | Description                                                                           |
| ------------ | --------- | ------------------------------------------------------------------------------------- |
| `Z_PK`       | `INT`     | ID of the asset (primary key)                                                         |
| `ZDIRECTORY` | `VARCHAR` | Internal directory the asset is stored in. Subdirectory of `<library_file>/originals` |
| `ZFILENAME`  | `VARCHAR` | Internal file name of the asset                                                       |

### Albums

| Table           | Description                      |
| --------------- | -------------------------------- |
| `ZGENERICALBUM` | General information about albums |

#### Columns

| Column          | Type      | Description                                 |
| --------------- | --------- | ------------------------------------------- |
| `Z_PK`          | `INT`     | ID of the album (primary key)               |
| `ZTITLE`        | `VARCHAR` | Name of the album                           |
| `ZPARENTFOLDER` | `INT`     | ID (`Z_PK`) of the parent album, if present |
| `ZKIND`         | `INT`     | Type of the album. More information below.  |
| `ZTRASHEDSTATE` | `INT`     | `1` if the album is trashed, `0` otherwise  |

#### Album kinds

Albums can have different types. Find the currently known values below:

| Value  | Description                          |
| ------ | ------------------------------------ |
| `3999` | Root album (not visible to the user) |
| `4000` | Folder that may contain other albums |
| `2`    | Regular album                        |
| `1505` | iCloud album                         |