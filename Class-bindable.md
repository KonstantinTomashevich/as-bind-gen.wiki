## Usage
Parses next class declaration and inner functions declarations. Functions declarations are parsed as `Function` bindables. Example:
```c++
//@ASBindGen Class ObjectType=Ref
class IngameClientActivity : public Activity
{
...
public:
    //@ASBindGen Constructor UseUrho3DScriptContext_arg0
    IngameClientActivity (Urho3D::Context *context);
    virtual ~IngameClientActivity ();

    ...

    //@ASBindGen Function OverrideName=get_serverAdress
    Urho3D::String GetServerAdress ();
    //@ASBindGen Function OverrideName=set_serverAdress
    void SetServerAdress (Urho3D::String serverAdress);

    ...
};
```
It reads class `IngameClientActivity`, which derives from `Activity`. Also it reads this class constructors and methods.

**Note:** Each non-excluded class base should exists in `ASBindGen` readed classes or external classes (see `ExternalClass` bindable).
## Binding arguments
### ObjectType
**Must be specified!**
Sets class object type. Can be `Ref` (will be binded as `asOBJ_REF`), `Value` (will be binded as `asOBJ_VALUE`), `POD` (will be binded as `asOBJ_VALUE | asOBJ_POD`). Example:
```c++
//@ASBindGen Class ObjectType=Ref
class IngameClientActivity ...
```
### OverrideName
Overrides class binding name. All other bindables will be automatically informed about it. Example:
```c++
//@ASBindGen Class ... OverrideName=NewName
class OldName ...
```
### ExcludeBase_${baseName}
Base `baseName` will not be inherited in bindings.
```c++
//@ASBindGen Class ... ExcludeBase_Interfaces::Activity
class IngameClientActivity : public Interfaces::Activity ...
```