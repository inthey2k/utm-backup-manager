
[![Java CI with Maven](https://github.com/inthey2k/utm-backup-manager/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/inthey2k/utm-backup-manager/actions/workflows/ci.yml)


[Roadmap](ROADMAP.md) · [Contributing](CONTRIBUTING.md) · [Releases](https://github.com/inthey2k/utm-backup-manager/releases)

# UTM Backup Manager

UTM Backup Manager is a local web application for creating, managing,
and keeping track of backups of UTM virtual machines.

The application is designed for transparent file-based VM backups
without a proprietary backup format. VM packages are copied to a
configurable backup directory, while SQLite is used only for
supplemental application metadata.

> **Providers:** UTM on macOS and QEMU are implemented. The application
> contains a provider abstraction so additional virtualization platforms
> can be added in future versions.
## Roadmap

Planned features and upcoming improvements are listed in the
[project roadmap](ROADMAP.md).

## Features

-   Detects local UTM and QEMU virtual machines and shows whether they
    are running or stopped
-   Creates backups of one or multiple VMs in a single batch
-   Only allows backups of stopped VMs
-   Displays backup progress and allows a running backup job to be
    cancelled
-   Detects whether a stopped VM has changed since its latest backup
-   Identifies UTM VMs by their UTM UUID, so renaming a VM keeps its backup
    history together
-   Displays the logical size of local VMs
-   Shows existing backups in a VM-by-backup overview
-   Supports batch comments and notes for individual VM backups
-   Allows multiple backups of a VM to be marked as **Stable**
-   Protects Stable backups from deletion and excludes them from
    retention
-   Recognizes historical `*_stable` backup directories
-   Provides a configurable retention limit per VM
-   Marks retention candidates but **never deletes them automatically**
-   Allows individual VM backups to be deleted after confirmation
-   Deletes all current retention candidates in one confirmed step, or a
    manually selected set of backups
-   Stores supplemental metadata in SQLite
-   Provides German, English, and Spanish user interfaces
-   Shows the effective application configuration in the web interface
-   Listens on `127.0.0.1` by default and is therefore accessible only
    from the local computer

## Requirements

For version 1.5.0:

-   macOS
-   UTM installed, including the `utmctl` command-line tool
-   For QEMU VMs (optional): a directory with one subdirectory per VM
-   Java 21
-   Maven when building or running from source
-   A backup destination with enough free space

The configured backup directory must already exist. UTM Backup Manager
deliberately does **not** create the backup root automatically. This
prevents an unavailable external drive or mount from being silently
replaced by a local directory with the same path.

## Configuration

The repository contains a sample configuration file
`application.properties.example`.

Create your local configuration from the example:

```bash
cp application.properties.example application.properties
```

Then edit `application.properties` and adapt the values to your environment.

Example:

```properties
spring.application.name=utm-backup-manager
server.address=127.0.0.1
server.port=8085

vm.providers=utm
vm.utm.directory=/path/to/your/local/vms
vm.utm.package-suffix=.utm
vm.utm.cli=/path/to/utmctl
# Optional: UTM's built-in icon folder, only if it cannot be found from vm.utm.cli
#vm.utm.icons.directory=/Applications/UTM.app/Contents/Resources/Icons

# Optional second provider
# vm.providers=utm,qemu
# vm.qemu.directory=/path/to/your/qemu/vms

backup.root=/target/path/to/store/your/backups
backup.metadata-db=${user.home}/.utm-backup-manager/backup-manager.db
backup.legacy-state-file=${backup.root}/backup-state.tsv

spring.thymeleaf.cache=false
spring.messages.fallback-to-system-locale=false
```

Typical UTM installations on macOS store VM packages below:

```text
${user.home}/Library/Containers/com.utmapp.UTM/Data/Documents
```

and provide `utmctl` at:

```text
/Applications/UTM.app/Contents/MacOS/utmctl
```
This is the CLI executable of the Virtualization tool you use, with which the application 
communicates to fetch the list of VMs and request their status.

The paths may of course differ depending on the installation.
### QEMU (optional)

QEMU VMs are read from a directory that contains one subdirectory per VM.
Each VM directory must contain a top-level `.qcow2` or `.raw` disk image,
and its name is the VM id. Enable the provider next to UTM and set the
directory:

```properties
vm.providers=utm,qemu
vm.qemu.directory=/path/to/your/qemu/vms
```

A QEMU VM is reported as running when a visible process references its
directory. Only stopped QEMU VMs can be backed up. A missing `vm.qemu.directory`
is reported in the overview and does not stop UTM. Details and the status
limitations are in [docs/architecture/vm-provider.md](docs/architecture/vm-provider.md).

#### Notes
The real `application.properties` intentionally remains outside
`src/main/resources` and is excluded from Git. This prevents
machine-specific paths and settings from being packaged into the executable
JAR. The committed `application.properties.example` contains only example
values.

When the application is started from the project directory, Spring Boot
loads the external `application.properties`.

The SQLite database contains supplemental metadata and settings. The backup
directories themselves remain the primary source for the actual VM backup
data.

## Running from source

After configuring `application.properties`:

``` bash
mvn spring-boot:run
```

Then open `http://127.0.0.1:8085/` in a browser.

Run the test suite with:

``` bash
mvn clean test
```

## Building the executable JAR

Build the application with:

``` bash
mvn clean package
```

For version 1.5.0 the executable JAR is expected at:

```text
target/utm-backup-manager-1.5.0.jar
```

You can run the JAR file using:

```bash
java -jar target/utm-backup-manager-1.5.0.jar
```

from the project folder.

## How backups are stored

A backup batch is stored in a timestamped directory such as:

``` text
2026-10-01_1430/
├── BACKUP-INFO.txt
└── VMs/
    ├── Linux.utm/
    └── Server.utm/
```

A batch may contain one or several VMs. `BACKUP-INFO.txt` records
information about the batch, including the backup time, contained VMs,
and an optional comment.

UTM Backup Manager does not convert VM packages into a proprietary
archive format. The copied VM data remains directly accessible in the
filesystem.

During creation, a backup is first written to a temporary directory
whose name starts with `.incomplete-`. After a successful copy it is
moved to its final timestamped directory. When a backup is cancelled
normally through the web interface, its incomplete directory is cleaned
up.

## Stable backups

Any individual VM backup can be marked as **Stable**. Stable backups may
have their own Stable comment, are excluded from normal retention
candidates, and cannot be deleted while marked Stable. More than one
Stable backup per VM is allowed.

Historical backup directories whose names end in `_stable` are
recognized for compatibility with older backup workflows.

## Retention

The retention limit defines how many normal, non-Stable backups should
be retained for each VM. Retention is deliberately conservative: Stable
backups are excluded from the limit, backups exceeding the limit are
only marked as retention candidates, and **no backup is automatically
deleted**.

Deletion always remains an explicit user action.

## Backup deletion

The application can delete an individual VM backup from a batch
containing several VMs without deleting the other VM backups in that
batch. Stable backups are protected from deletion. When the last VM
backup is removed from a batch, the batch directory is removed recursively
together with its remaining content, such as the legacy `VM Shared Folder`
of older batches, and its batch metadata. Batches of older backups keep their
`VM Shared Folder` while other VMs remain in the batch.

### Manual cleanup

The backup overview has two buttons next to **Create backup**:

-   **Clean up backups** permanently deletes the backups that are
    currently retention deletion candidates. The server determines these
    candidates when the action runs, from the canonical VM histories of
    the current scan. The browser does not supply them. Stable backups are
    never included. If no backup is a candidate, the page says so and
    deletes nothing. The "would be deleted after the next backup" marker
    is not used for this action.
-   **Select backups to delete** enters a selection mode with a checkbox
    on each normal backup. Stable backups have no checkbox. **Delete
    selected backups permanently** asks for confirmation and lists every
    selected backup. **Cancel** leaves the mode and clears the selection.
    Choosing *Cancel* in the confirmation keeps the selection.

Both actions are disabled while a backup runs, and manual deletion is
refused while the automatic retention cleanup after a backup is still
running. The server validates the complete selection before it deletes
anything: an unknown backup or a Stable backup rejects the whole request.
Read-only backup storage blocks both actions. A failure while a deletion
is in progress can still leave the earlier removals in effect, and the
error message names the backup concerned.

## VM state and change detection

The application only creates backups of VMs reported as `STOPPED`.

The UTM provider uses `utmctl` to determine whether local VMs are
running or stopped. The QEMU provider determines runtime state from
running processes and reports uncertain states as `UNKNOWN`.

`RUNNING` and `UNKNOWN` both prevent backup creation. The application
does not automatically shut down a running VM.

For stopped VMs, the application can indicate whether the VM has changed
since its most recent acknowledged backup. This is a practical
indication for deciding whether another backup may be useful; it is not
a cryptographic comparison of complete VM contents.

## Status indicators in the overview

-   Each VM shows a provider badge, such as `UTM`, next to its name.
-   The header shows whether each enabled provider was queried successfully
    (`Active`) or not (`Unavailable`). A provider whose VMs cannot be listed,
    or whose VM states are incomplete, is explained in a warning above the
    overview. Its existing backups stay visible.
-   VMs of providers that the backup writer does not support yet are shown,
    but they cannot be selected for a backup.
-   If the backup storage is read-only, a warning explains why. Existing
    backups stay readable, while creating backups and the Stable, note and
    delete actions are disabled. The application enforces these rules on
    the server as well.
-   Batches that could not be shown completely are listed above the
    overview. Their affected backups are marked `BATCH ISSUE`. A backup whose
    state file cannot be read is kept protected as Stable.

## Safety and data integrity

The application follows deliberately conservative rules:

-   a VM must be stopped before a backup can be started
-   the backup root must already exist
-   Stable backups cannot be deleted
-   retention never performs automatic deletion
-   source VM files are copied, not modified or removed
-   incomplete backups are kept separate from completed backup
    directories while copying
-   supplemental SQLite metadata is kept separate from the actual VM
    backup data

As with any backup software, important backups should be tested
independently before relying on them for disaster recovery.

## Known limitations in 1.5.0

-   **Only UTM on macOS and QEMU VMs in a directory are implemented.** The provider
    architecture is extensible, but other virtualization platforms are
    not yet supported. Please see [CONTRIBUTING.md](CONTRIBUTING.md) if you would 
    like to extend the application with new providers.
-   **QEMU runtime state is inferred from processes.** A QEMU process whose
    arguments the operating system hides, for example one started with sudo,
    makes the QEMU VMs it might belong to show as UNKNOWN, and those VMs cannot
    be backed up until the process is gone.
-   **VM shutdown is not yet automated.** Running VMs must be stopped before
    starting their backup. In a future release, the application will ask if it
    should shut down a VM before backing it up.
-   **Only one backup job can run at a time.**
-   **A hard application or system termination can leave a
    `.incomplete-*` directory behind.** You will have to delete such directories 
    manually. Normal cancellation through the web interface cleans up those files.
-   **Sparse disk images may consume substantially more physical space
    in the backup destination.** I.e. the backup file size amounts to the size of 
    the virtual disk, not its actual use. Whether sparse regions are preserved
    depends on the destination filesystem and storage/mount
    implementation. Plan backup capacity according to the logical VM
    size when in doubt.
-   **Change detection is timestamp-based.** It is just an operational hint,
    not a byte-for-byte or cryptographic comparison. I.e. merely starting a VM can 
    cause the application to mark it as "Changed", even if you did not make any 
    changes to it.
-   **The web interface is intended for local use only.** Authentication and
    remote multi-user operation are not part of version 1.5.0.

## Technology

UTM Backup Manager 1.5.0 uses Java 21, Spring Boot 4.1.1, Spring MVC,
Thymeleaf, SQLite and embedded Tomcat.

The application uses a provider abstraction for virtualization-specific
integration. Version 1.5.0 includes providers for UTM on macOS and QEMU.

## Screenshots
### Backup Overview
The main page lists all your existing VMs as columns and their backups as 'cards' below them.
VMs are grouped by provider and sorted alphabetically by their current name. Each VM header shows
the size of the local VM, and each backup card shows the size of that backup, for example `117 GB`
or `1.2 GB`. A VM shows its icon when UTM has one configured, either a custom image stored in the VM or one of
UTM's built-in icons. Otherwise a coloured circle with the VM's initials is shown.

![UTM Backup Manager - Overview](docs/screenshots/01-overview-of-vms.png)

### Create Backup
When you click the button to create a new backup, the following dialog allows you to select which 
VMs to backup and write a comment to the backup. E.g. "Before updating the kernel". This comment
will be stored in the file `BACKUP-INFO.txt` and is kept for all VMs included in the backup job.
Later, you can add individual notes to a single VM backup (see below).

![UTM Backup Manager - Create new backup](docs/screenshots/02-create-backup.png)

### Backup Progress
Once the backup has started, no second backup can be initiated until it is finished. The overview
page shows the current progress of copying the file, indicating the currently backed-up VM with a 
spinning icon, and the waiting VM(s) with a clock icon. 

![UTM Backup Manager - Backup running](docs/screenshots/03-backup-running.png)

The progress shows the percentage and the copied size, for example `31 % copied (15.1 of 48.3 GB)`, 
and the currently backed-up VM shows its own copied and total size, for example `5.3 / 17.8 GB`. 
The browser tab title shows the running backup or deletion, and a finished job is shown there until 
you focus the tab again.

![UTM Backup Manager - Backup Progress](docs/screenshots/03-backup-progress.png)

### Settings
In the menu in the top-right corner you can configure the number of backups 
you want to keep on top of the ones marked as "Stable", which will not be cleaned up automatically.

Secondly, you can select your language to show the application's texts. Currently available are English,
German, and Spanish. If you want to add more languages, just copy `messages.properties` to e.g. 
`messages_it.properties` (for Italian), and translate the texts inside it. Switching the language
takes effect, immediately.

Lastly, the button "Show configuration" displays the values set in the `application.properties`.
Provider settings are grouped under the provider's name, and global settings are listed separately.

![UTM Backup Manager - Settings](docs/screenshots/04-settings-menu.png)
![UTM Backup Manager - Configuration Dialog](docs/screenshots/05-configuration-dialog.png)

### Cancelling a Running Backup
Next to the list of VMs in the progress panel there is a button "Cancel backup" to cancel the running 
copying process. When you cancel a backup, the files that have been copied so far will automatically 
be deleted.
![UTM Backup Manager - Cancel Backup](docs/screenshots/06-cancel-backup-dialog.png)

### Writing a Note to a Backup
When you create a new backup, you can write a comment to it. This comment applies to all VMs that are 
copied with that backup. If you want to add more info to an individual VM backup, you can use the "Note" 
button in each card to enter info on a certain backup. For backups in the current format, the note and the Stable
flag are stored in the backup itself (`BACKUP-STATE.properties`), so they travel with the backup medium.

![UTM Backup Manager - Edit Note to Backup](docs/screenshots/07-edit-note-to-backup.png)

## Issues

If you find a problem in the application, feel free to report it at https://jira.fjordkommission.de

## Project status

Version 1.5.0 adds multi-provider support and QEMU integration alongside UTM.

## License

UTM Backup Manager is licensed under the GNU General Public License v3.0
(GPL-3.0-only). See the `LICENSE` file for details.
