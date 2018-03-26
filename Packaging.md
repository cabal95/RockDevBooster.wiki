# Overview

Packaging is a very process oriented function. So why are you doing it by hand each time? You do the exact same steps each time, or at least you are supposed to. This is something that can be automated, so you should be automating it and not looking for where you wrote down the instructions with all the steps to be completed.

# Building Plugins

Once you have your packaging file written then building the plugin file is a simple process. Head on over to the Package tab, click the Build Package button and select the .json file that you previously built. Once you do that, the following will happen.

1. If the ProjectFile exists then the chosen Visual Studio version will be used to build the project in Release configuration.
2. A file save dialog pops up asking you to pick the .plugin file to save the build to.
3. The files from ControlsPath are copied to the staging directory, if any exist.
4. The files from ThemesPath are copied to the staging directory, if any exist.
5. The files from WebhooksPath are copied to the staging directory, if any exist.
6. If the ProjectFile exists, then the built DLL is copied to the staging directory.
7. Any extra DLLs that are specified will be copied to the staging directory.
8. SQL scripts are copied into the staging directory, if they are specified.
9. Any additional files that are specified will be copied to the staging directory.
10. All filenames that have been copied into the staging directory are merged with any filenames specified in the RemoveFilesOnUninstall array. The results are placed into `install/deletefile.lst`.
11. Any filenames specified in the RemoveFilesOnInstall array are placed into `uninstall/deltefile.lst`.
12. The staging directory is zipped up into the filename you picked in the save dialog.

As you can see, there are quite a few steps performed for you automatically. If you have a rather complex plugin it may take one or two attempts to get the file options set correctly. However, it would also probably take you one or two attempts (if not more) to get the plugin zip file built correctly by hand. Once you have correctly defined the JSON file all the steps to build the plugin zip file will be performed in the same sequence for you.

# File Format

The packaging file is a JSON file with the following fields.

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Usage</th>
      <th>Default</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Name</td>
      <td>Title of this plugin <em>(required)</em></td>
      <td></td>
    </tr>
    <tr>
      <td>Organization</td>
      <td>Name of the organization distributing this plugin <em>(required)</em></td>
      <td></td>
    </tr>
    <tr>
      <td>ProjectFile</td>
      <td>Relative path and filename to the csproj file to build <em>(optional)</em></td>
      <td>com.{Organization:LowerSafe}.{Name:Safe}.csproj</td>
    </tr>
    <tr>
      <td>PluginPath</td>
      <td>RockWeb relative path where the controls will be placed</td>
      <td>Plugins\com_{Organization:LowerSafe}\{Name:Safe}</td>
    </tr>
    <tr>
      <td>ControlsPath</td>
      <td>Relative path to the directory containing all the files to be copied to the {PluginPath} directory</td>
      <td>Controls</td>
    </tr>
    <tr>
      <td>ThemesPath</td>
      <td>Relative path to the directory containing all the theme files to be copied to the RockWeb\Themes directory</td>
      <td>Themes</td>
    </tr>
    <tr>
      <td>WebhooksPath</td>
      <td>Relative path to the directory containing all the webhook files to be copied to the RockWeb\Webhooks directory</td>
      <td>Webhooks</td>
    </tr>
    <tr>
      <td>InstallSql</td>
      <td>Relative path and filename to the SQL script file that will be executed during install</td>
      <td></td>
    </tr>
    <tr>
      <td>UninstallSql</td>
      <td>Relative path and filename to the SQL script file that will be executed during uninstall</td>
      <td></td>
    </tr>
    <tr>
      <td>DLLs</td>
      <td>Array of additional DLL filenames to be copied to the RockWeb\bin directory</td>
      <td></td>
    </tr>
    <tr>
      <td>Copy</td>
      <td>Array of objects defining additional files to be copied</td>
      <td></td>
    </tr>
    <tr>
      <td>RemoveFilesOnInstall</td>
      <td>Array of filenames in the RockWeb directory to be deleted at install time</td>
      <td></td>
    </tr>
    <tr>
      <td>RemoveFilesOnUninstall</td>
      <td>Array of filenames in the RockWeb directory to be deleted at uninstall time</td>
      <td></td>
    </tr>
  </tbody>
</table>

## Copy Objects

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Usage</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Source</td>
      <td>Relative path to a file to be copied</td>
    </tr>
    <tr>
      <td>Destination</td>
      <td>Relative path in the RockWeb directory to copy the file into</td>
    </tr>
  </tbody>
</table>

## Example File

```json
{
  "Name": "Demo Plugin",
  "Organization": "Rock Solid Church Demo",
  "ProjectFile": "com.rocksolidchurchdemo.DemoPlugin.csproj",
  "PluginPath": "Plugins\\com_rocksolidchurchdemo\\DemoPlugin",
  "ControlsPath": "BlockFiles",
  "ThemesPath": "Themes",
  "WebhooksPath": "Webhooks",
  "InstallSql": "SQL\\install.sql",
  "UninstallSql": "SQL\\uninstall.sql",
  "DLLs": [
    "RestSharp.dll"
  ],
  "Copy": [
    {
      "Source": "README.txt",
      "Destination": "Plugins\\com_rocksolidchurchdemo\\DemoPlugin.txt"
    }
  ],
  "RemoveFilesOnInstall": [
    "bin/OldSupport.dll",
    "{PluginPath}/Styles/oldstyle.css"
  ],
  "RemoveFilesOnUninstall": [
    "App_Data/random_generated_file.txt"
  ]
}
```

A few notes about paths.

1. As you can see above, paths can be delimited by either `\` or `/`, but JSON requires you to actually use `\\` when using the backspace so you may want to just standardize on `/` if when referencing local file system paths.
2. Source paths can have `..` in them, so you can actually reference files outside the directory structure of your plugin.
3. The following replacement values are available in path names: `{Name}`, `{Organization}`, `{PluginPath}`, `{ControlsPath}`, `{ThemesPath}`, `{WebhooksPath}`.

We showed above the `PluginPath` and `ProjectFile` in the file, even though they wouldn't actually be needed. The values you see above are a sample of what would have been auto-calculated from the given `Name` and `Organization` values.

## Realistic File

Because many of these values have sane defaults, if you setup your directory structure to match then your packaging file could be as simple as

```json
{
  "Name": "Demo Plugin",
  "Organization": "Rock Solid Church Demo"
}
```