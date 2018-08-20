During the Unreal 4.20 release cycle, Screenwriter was updated to utilize the GraphEditor interface of Unreal, instead of only using the SNodePanel interface.

This brought with it some minor breaking changes that should only take a few minutes to rectify using this guide.

# Code Breaking Changes
The C++ Interface was deprecated in the UAct class, you should refer to it's header file for the replacement functions. The deprecated functions will now call the new replacement functions, but you should still directly call them.

## Old Methods
`void GetAllChildNodes(TSubclassOf<UAction> FilterClass, UAction * ParentNode, TArray<UAction *> & ChildNodes)`

`void GetConditionalChildNodes(UObject * WorldContextObject, TSubclassOf<UAction> FilterClass, UAction * ParentNode, TArray<UAction *> & ChildNodes)`

`void GetNodeBranches(TSubclassOf<UBranch> FilterClass, UAction * ParentNode, TArray<UBranch *> & OutBranches);`

## New Methods
`void GetChildActionsConditionally(UObject * WorldContextObject, TSubclassOf<UAction> FilterClass, UAction * Parent, TArray<UAction *> & Children) const`

`void GetAllChildActions(TSubclassOf<UAction> FilterClass, UAction * Parent, TArray<UAction *> & Children) const`

`void GetBranchesOf(TSubclassOf<UBranch> FilterClass, UAction * ParentNode, TArray<UBranch *> & OutBranches) const`

# Blueprint Breaking Changes
The Blueprint Interface for UAct has the same deprecated functions as above, the Editor should generate warnings for the usage, replace them as directed.

# Updating the Act Assets
Act Assets received an update to the way they are visualized, in that they use an UEdGraph object and UEdGraphNodes, included as an Editor-Only property on the Act. This Graph must be populated before you can resume editing your Acts.

## Act Upgrade Blutility
Included with the update is a _Blutility_ that will update all selected UActs in the Content Browser, please refer to the [UE4 User Manual](https://docs.unrealengine.com/en-us/Editor/Scripting-and-Automating-the-Editor/Scripting-the-Editor-using-Blueprints) for how to enable the **Blutility Shelf** to use the Script. 

Once you have the Blutility Shelf visible, Ensure the Content Browser has **View Options->Show Plugin Content** enabled, then select all your Act's in the content browser. In the Blutility Shelf, **Act_Upgrader** should be visible, double click it to Upgrade all the selected acts at once.

## Upgrade Alternative
If you're not comfortable upgrading all the Acts at once, opening each Act in the Graph editor will upgrade it at opening time. Both methods are **UNDO** reversible. But, you should still ensure you are using a good source control client for versioning.

### Help Me!
If you run into any trouble, email me via the address listed on my UE4 Marketplace profile.