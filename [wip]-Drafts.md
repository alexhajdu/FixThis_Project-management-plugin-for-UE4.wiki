# WIP documents

### Local data
The file is saved within the plugin folders - `../Plugins/FixThis/FixThisData.dat`
Keep data object under source control for easy resolving of the potential file corruption...




# About

FixThis is an advanced project management plugin for the Unreal Engine. It's working either offline or synced with selected 3rd party project management solutions.

The plugin works in both C++ or Blueprints projects

Supported versions: 4.21, 4.22

### Features
* Create tasks from blueprint comments
* Create tasks right in the level in the form of visual note
* Minimize distractions while switching the applications and create tasks right in the editor

# Installation

To share the plugin with your team it's necessary to install FixtThis as a project plugin. Installing this way you keep the plugin within the project folders structure so you can add it under source control.

1. Download and install the plugin from Unreal Launcher 
1. Locate the installed plugin ( usually _C:\Program Files\Epic Games\UE_4.xx\Engine\Plugins\Marketplace\FixThis_ )
1. In your project create a _Plugins_ folder and copy the previously located plugin so the path will be _<Project>/Plugins/FixThis_

# Getting started

### Main panels

The plugin contains three main parts. In the header, you can see the plugin version, working mode, and sync status.
In the top right there are two buttons: Setup and Tasks.

### Setup

#### Connecting to trello board
#### Creating new trello board
#### Connecting to the the non FixThis trello board ( not recommended )

### Tasks

FixThis is working with 3 types of tasks
* Blueprint
* Level
* Generic ( valid only in the online mode )


### Offline vs Online

You can switch from offline to online anytime. It means, you can start offline and after a couple of weeks, you can go online. All your tasks will be automatically recreated on the server and you can enjoy the benefits of online mode.




#### Blueprint tasks
Blueprint tasks are living in the blueprints. If you are working online, tasks are also created and modified in your board within Blueprints column.

#### Level tasks

#### Generic tasks

# Modes

The plugin is working offline or in tandem with the 3rd party project management solutions.

## Offline mode

All tasks are created in the project and no task is synced to the server.

## Online mode

Adds members, tags, and comments.??
### 3rd party integrations
Currently, Trello is the only integration fully implemented. 
Jira integration is under development.


# License

The MIT License (MIT)

Copyright (c) 2019 Mr.Fox and friends, s.r.o

Permission is hereby granted, free of charge, to any person obtaining a copy of this
software and associated documentation files (the "Software"), to deal in the Software
without restriction, including without limitation the rights to use, copy, modify, merge,
publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons
to whom the Software is furnished to do so, subject to the following conditions:
The above copyright notice and this permission notice shall be included in all copies or
substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER
IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR
IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.