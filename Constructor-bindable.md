## Usage
It's `Function` bindable, configured for reading classes constructors. Parses next class constructor declaration. Example:
```c++
//@ASBindGen Class ObjectType=Ref
class MainMenuActivity : public Activity
{
...
public:
    //@ASBindGen Constructor UseUrho3DScriptContext_arg0
    MainMenuActivity (Urho3D::Context *context);
...
};
```
It reads constructor declaration of `MainMenuActivity`.
## Binding arguments
[[See Function bindable.|Function-bindable#binding-arguments]]