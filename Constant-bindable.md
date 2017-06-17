## Usage
Parses next constant declaration. Example:
```c++
//@ASBindGen Constant
const Urho3D::StringHash DIPLOMACY_OFFER_PEACE ("DiplomactOfferPeace");
```
It reads `DIPLOMACY_OFFER_PEACE` constant of type `Urho3D::StringHash`.
## Binding arguments
### OverrideType
Overrides binding type. Example:
```c++
//@ASBindGen Constant OverrideType=NewConstantType...
const OldConstantType constant;
```
### OverrideName
Overrides binding name. Example:
```c++
//@ASBindGen Constant ... OverrideName=NewConstantName
const ConstantType OldConstantName;
```
### AddNamespaceToName
Adds namespace to constant accessor in generated wrapper. Useful in situations like this:
```c++
namespace DiplomacyOfferPeace
{
//@ASBindGen Constant ... AddNamespaceToName=DiplomacyOfferPeace
const Urho3D::StringHash ENEMY_NAME_HASH ("EnemyNameHash");
}
```