# Data and backups

Stage Visuals processes footage locally. Projects, imported media, assets,
preview proxies, renders, and preferences are stored outside the application
installation at:

```text
%APPDATA%\Stage Visuals\data
```

Paste that path into the File Explorer address bar to open it. The setup and
portable versions use the same application-data location.

## Back up safely

1. Finish or cancel active renders.
2. Save open projects and quit Stage Visuals.
3. Copy the entire `data` folder to another drive or backup service.
4. Keep the folder structure intact.

Back up before an important application update, Windows reset, disk cleanup, or
move to another computer. Restoring is safest when Stage Visuals is closed: place
the backed-up contents at the same path, then launch the same or newer app version.

## Updates and uninstall

Application updates replace installed program files, not this data folder. The
Windows uninstaller intentionally preserves user data so reinstalling can reuse
it. Removing the portable application folder also leaves application data in
place.

If you want to erase everything, first make any backup you need, uninstall or
delete the app, and then remove the Stage Visuals data manually. This cannot be
undone and also removes cached source media and completed renders stored there.

## Browser-development data

Developer browser builds store data in `studio/.data`; that location is separate
from the installed desktop app and is not migrated automatically. Most users will
never have this folder.

## Privacy

Video analysis and rendering run locally. Stage Visuals does not require a cloud
account for projects. An internet connection is only needed for downloading the
app and using GitHub support pages.
