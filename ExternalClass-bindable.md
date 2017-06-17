## Usage
Short declaration of any external class, which your classes will inherit. Defines external class name and its registrator call template (as next command-comment). Example:
```c++
//@ASBindGen ExternalClass Name=Object ExcludeSubclassRegistration
//@ASBindGen    Urho3D::RegisterObject <${templateName}> (engine, ${bindingName});
```
This command-comments declare `Object` external class and its registator call template (in next command-comment).

## Binding arguments
### Name
Defines external class binding name. Example:
```c++
//@ASBindGen ExternalClass Name=Object ...
```
### ExcludeSubclassRegistration
If not `nil`, then don't add subclass convertation functions. Useful if your external class registrator does it. Example:
```c++
//@ASBindGen ExternalClass ... ExcludeSubclassRegistration
```