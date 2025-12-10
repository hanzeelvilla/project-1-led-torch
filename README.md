# How to use GIT with KiCad

## Gitignore

| Gitignore Pattern | File/Folder Type                                 | Primary Reason for Ignoring                                                                                                                                                                                 |
| :---------------- | :----------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `*gerber*`        | Manufacturing Output Files (Gerber, Drill, etc.) | They are **derived files** generated from the PCB design (`.kicad_pcb`). They should not be tracked by Git as they inflate the repository and are fully regenerable.                                        |
| `*backups*`       | Backup Files/Directories                         | They are temporary and safety backup copies automatically created by the system or KiCad. They contain redundant information and change constantly, which would lead to unnecessary merge conflicts.        |
| `*.lck`           | Lock Files                                       | These are **temporary files** that KiCad creates to indicate that a file is currently being edited. They prevent simultaneous editing by multiple users and are automatically deleted when KiCad is closed. |
| `\#*#`            | Autosave Files                                   | These are **temporary backup copies** created during the editing process (files starting and ending with `#`). Their sole purpose is crash recovery.                                                        |
| `_autosave-*`     | Autosave Files                                   | These are **temporary backup copies** with the `_autosave-` prefix. Similar to the above, their content changes constantly while you work.                                                                  |
| `*.kicad_prl`     | Local Project Preference File                    | Contains **display and user interface** settings specific to your machine (zoom level, window positions, visible layers). It is automatically regenerated when the project is opened and closed.            |
