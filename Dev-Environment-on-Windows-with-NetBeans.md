## Prerequisites

1. [Download](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) and install JDK 8, 64-bit.
1. [Download](https://netbeans.org/downloads/) and install the NetBeans IDE. The Java SE package is enough.
1. Download the [latest release](https://github.com/GooBox/goobox-sync-storj/releases/latest) of the sync app and extract it on the local storage. Test that it works.

## Import the project

1. Start the NetBeans IDE.
1. Call `Team > Git > Clone...` from the main menu.
1. Enter `https://github.com/GooBox/goobox-sync-storj.git` in `Repository URL`.
1. Click `Next`.
1. Click `Select All` to select all remote branches.
1. Click `Next`.
1. Click `Finish`.
1. Click `Open Project`.

## Build and run the project

1. Call `Run > Build Project` from the main menu to build the source code.
1. Call `Run > Set Project Configuration > Customize...` from the main menu.
1. Select the `Run` category.
1. Select `io.goobox.sync.storj.App` for `Main class`.
1. Set the location of the extracted sync app (step 3 from Prerequisites) as the `Working directory`.
1. Click `OK` to save the changes.
1. Call `Run > Run Project` from the main menu to run the app.
1. Look at the `Output` pane for the app's output.


