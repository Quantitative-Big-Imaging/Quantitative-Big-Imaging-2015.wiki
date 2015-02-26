# About and Getting Started
- KNIME Website: http://knime.org
- Examples, Tutorials, Webinars on KNIME Image Processing: http://knime.imagej.net
- [Image Processing Example Workflows](https://tech.knime.org/community/image-processing#exampleworkflows)
- Need help? Ask in the KNIME Forum: http://tech.knime.org/forum

# Setup
## on D61.1 Machines
KNIME is already installed so you can start it by typing ```Alt+F2``` (a Run Application dialog appears) and type ```knime``` and click run 

## On your local machine

- To install KNIME follow the instructions on http://tech.knime.org/wiki/install-knime-image-processing
- Click the download link and download the version with Community Extensions


## Updating to the latest Image Processing Extensions

It might be necessary to uninstall the old version, before you can update to the newest

### Uninstalling the old version (should not be necessary for the D61.1 computers, but if you have installed KNIME yourself, you might want to try)

1. Go to the Help menu Help->Install New Software...
1. Click 'What is already installed'
1. Select all that start with 'KNIME Image Processing'
1. Click 'Uninstall'

### Installing the latest Image Processing Extensions

1. Go to the Help menu Help->Install New Software...
1. Click 'Available Software Sites'
1. Check the box next to 'Stable Community Contributions' and click Ok
1. Select 'Stable Community Contributions' in the 'Work with' menu
1. Expand 'KNIME Community Contributions - Imaging'
  1. Check 'KNIME Image Processing - ImageJ Integration (Beta)' and click 'Next'
  1. Complete the install
  1. Click 'OK' when it warns you about installing unsigned content

# Knime Basics

- Creating a node can be done by going to the 'Node Repository' and finding it inside the tree or typing the name next to the magnifying glass icon. 
- Under each node is a status light
 - red indicates not configured or connected correctly
 - yellow indicates configured correctly, but not executed
 - green indicates configured and executed
 - A blue progress bar indicates the current status (if it is executing)
- Double clicking a node will show you its 'Configure' dialog
- Right clicking a node will bring up a menu with many options
 - 'Execute' runs the node and all previous nodes which need to be run to complete the given task
 - 'Reset' resets the current node (clears the output) and resets all subsequent nodes
 - One of the last options is usually the '... Table' which contains the results (only after execution)

# Loading Workflows

An existing workflow can be loaded from a folder or a zip file (that has been exported from KNIME).

1. Select ```File -> Import KNIME Workflow...```
1. If it is a directory, then select 'Select Root Directory' and click 'Browse..'
1. If it is a zip file, then select 'Select archive file' and click 'Browse...'
1. _If you have downloaded the file with a web-browser it probably is in your 'Downloads' folder_
1. Select the 'Destination' (in your workspace) by clicking 'Browse' in 'Select Destination' tab
1. Click Finish

# Workflow Variables

In KNIME it is possible to have 'Workflows Variables' these are parameters that can be set externally to adjust settings like the 'Noise Level'.
### Add a new workspace variable
1. Right click the workflow you are working on
1. Select 'Workspace Variables'
1. Click the 'Add' button
1. Type a unique name (so you can identify later)
1. Select the type 
 - 'DOUBLE' for a decimal / floating point value
 - 'INTEGER' for a natural / round number
 - 'STRING' for a name or character
1. Set the default value (this can be changed later)



