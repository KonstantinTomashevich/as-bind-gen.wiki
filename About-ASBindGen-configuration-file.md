## Configuration file syntax.
`ASBindGen` reads configuration from `lua` file, specified from command line. Basic configuration file template:
```lua
local myConfigurationTable = {}
-- Then set all configuration options.
...
-- And return it.
return myConfigurationTable
```
## List of configuration options.
### pathPrefix
`ASBindGen` open input files as `${pathPrefix}/${projectDir}/${filePath}`.
### projectDir
`ASBindGen` open input files as `${pathPrefix}/${projectDir}/${filePath}`.
### bindingsDir
`ASBindGen` writes bindings to `${pathPrefix}/${projectDir}/${bindingsDir}/${filePath}`.
### bindingsFileName
Main bindings files will be called `${bindingsFileName}.hpp` and `${bindingsFileName}.cpp`.
### bindingsGeneratorCommand
Command-comments starts with it. Usually it is `//@ASBindGen`.
### files
List of files which will be readed and parsed.
### outputHppFileTemplate
Path to file with template for output header, should contain these command-comments:
* `WriteIncludes`
* `WriteBody`

Example file content:
```c++
#pragma once
#include <Urho3D/AngelScript/Script.h>
#include <Urho3D/ThirdParty/AngelScript/angelscript.h>
#include <Urho3D/AngelScript/APITemplates.h>
//@ASBindGen WriteIncludes

namespace Colonization
{
namespace Bindings
{
//@ASBindGen WriteBody
}
}
```
### outputCppFileTemplate
Path to file with template for output C++ object, should contain these command-comments:
* `WriteIncludes`
* `WriteBody`

Example file content:
```c++
#include <Colonization/BuildConfiguration.hpp>
#include <Urho3D/ThirdParty/AngelScript/angelscript.h>
#include <Urho3D/AngelScript/APITemplates.h>
//@ASBindGen WriteIncludes

namespace Colonization
{
namespace Bindings
{
//@ASBindGen WriteBody
}
}
```