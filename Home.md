# Welcome to Input Sequence plugin wiki

Here you can find all basic information about plugin functionality and go through all steps to configure and use it in your own project:
1. Configure **Input Settings**
2. Configure **Input Sequence Asset**
3. Node classes
4. Configure **Input Sequence Event**
5. Props on asset and nodes

## 1. Configure Input Settings
Plugin is built around Unreal Engine **Input Settings**. At the moment it works with _Action Mappings_ and float _Axis Mappings_. Plugin is using _Action Names_ and _Axis Names_ in a very same manner as Unreal Engine _bindings_ do. Go to **Project Settings** and fill _Action Mappings_ and _Axis Mappings_ for your project on **Input** page:

![InputSettings](https://user-images.githubusercontent.com/19683396/189621186-57dd5e50-bdac-4ac7-923a-6b58b680afdb.png)

## 2. Configure Input Sequence Asset
When Unreal Engine **Input Settings** are configured, it is time to create **Input Sequence Asset**. You can create it either from _Content Browser_ context menu or with _Content Browser_ `+ Add` button. It can be found under _Misc_ Category:

![02_ContentBrowser_Add_Misc_Create](https://user-images.githubusercontent.com/19683396/183248763-9ad3c3f1-3577-472d-9c18-8fdb51c0a6b9.png)

**Input Sequence Asset Editor** is based on Unreal Engine **Graph Editor** and most of its features are provided in the same way as in other Unreal Engine Graph Tools:
* Nodes Creation with context menu
* Nodes Selection with Mouse Left Button and modifier keys
* Copy, Paste, Delete, Cut, Duplicate commands around Selection with keyboard
* Comment command around Selection with keyboard
* Nodes dragging and positioning with Mouse Left Button
* Pins connection and disconnection with Mouse Left Button and modifier keys

![InputSequenceAssetEditor](https://user-images.githubusercontent.com/19683396/189622247-528a38f6-8b93-4c51-9da4-d60123313e89.png)

## 3. Node classes
| Node | Description |
| ---- | ----------- |
| ![04_Nodes_StartNode](https://user-images.githubusercontent.com/19683396/183249592-f57ce395-3ff3-4f4c-b751-5e8eaca0f34c.png) | **Start node** is root node of **Input Sequence Asset** graph. It denotes an entry point for all logic that is placed here. There is no other responsibilities for this node. **Start node** can not be deleted or copied. |
| ![04_Nodes_GoToStartNode](https://user-images.githubusercontent.com/19683396/183249620-e9b498ba-f2e0-4c4f-902f-d4a4ae4288a0.png) | **Go To Start node** resets **Input Sequence Asset** to initial state (in the sense of State Machines). This is the only responsibility of this node. |
| ![04_Nodes_PressNode](https://user-images.githubusercontent.com/19683396/183249631-e2aa5147-ddcb-4dff-b83b-7df8076ae8e9.png) | **Press node** is main node that allows you to process _Input Action Events_ and their sequences. You can add new _Input Actions_ to it with ![05_Button_Add](https://user-images.githubusercontent.com/19683396/183251014-401d3d89-df81-4c64-8078-a1b55980cc2d.png) button. If you need to remove already added _Input Action_ just use ![05_Button_Remove](https://user-images.githubusercontent.com/19683396/183251037-38020975-b187-4037-9742-faabc633d05f.png) button. Every added _Input Action_ on **Press node** supports two modes: **CLICK** mode (is default one) and **HOLD** mode. When **Press node** goes to **HOLD** mode for one of _Input Actions_ added, then corresponding **Release node** is created and connected automatically. When **Press node** goes back to **CLICK** mode **Release node** is destroyed. Use ![05_Button_Toggle](https://user-images.githubusercontent.com/19683396/183251084-d4704318-bae8-4199-a360-a21595496831.png) button to toggle between this two modes. **Press node** contains props that will be described in **Props** paragraph. |
| ![04_Nodes_ReleaseNode](https://user-images.githubusercontent.com/19683396/183249639-f615821e-2e4e-4bda-8388-b2128b43e258.png) | **Release node** is paired node for one of _Input Actions_ added on **Press node** in **HOLD** mode. **Release node** contains props that will be described in **Props** paragraph. **Release node** can not be deleted or copied separately from corresponding **Press node**. |
| ![04_Nodes_HubNode](https://user-images.githubusercontent.com/19683396/183249661-7e088167-d08f-431a-89d6-bf0267d76818.png) | **Hub node** is experimental. It allows you to split one execution path to more than one branches. However, it is not very handy to use both tick reset and **Hub node** at the same time - one branch can easily reset whole asset and so reset all other branches. You can add new branch to it with ![05_Button_Add](https://user-images.githubusercontent.com/19683396/183251014-401d3d89-df81-4c64-8078-a1b55980cc2d.png) button. If you need to remove already added branch just use ![05_Button_Remove](https://user-images.githubusercontent.com/19683396/183251037-38020975-b187-4037-9742-faabc633d05f.png) button. |

## 4. Input Sequence Event

**Input Sequence Event** is abstract blueprintable class that is supposed to be parent class for C++ or BP child classes. There is no need to create instances of this class or its child classes, because its logic is executed through class default object. You can setup collection of this events on each **Press node** and each **Release node** when node is entered (parent node is passed) , passed (_Input Action Events_ are matched to node's ones) and node reset (entered node can cause reset itself, but also can be reset from other sources). During execution nodes are providing their contexts as function call params (i.e. state context params - one _Object_ param and one _String_ param). In a very same way object that is using **Input Sequence Asset** and is calling its main _OnInput_ method can provide it's own context as function call params (i.e. calling context params - one _Object_ param and one _String_ param).

**Input Sequence Event** reset means reset of all entered nodes and reset of nodes internal parts. There are several possible ways to reset **Input Sequence Asset**:
* If you are using _Is Reset After Time_ prop then entered node will cause reset if no any progress will be made in configured period of time (_Reset After Time _prop) [reset by node 1]
* If you are using _Require Precise Match_ prop then entered node will cause reset if unmatched _Input Action Events_ are met [reset by node 2]
* **Go To Start node** always cause reset [reset by node 3]
* you can always request reset yourself with _RequestReset_ method of **Input Sequence Asset** [reset by external 1]

In one moment there can be more than one sources causing reset. For example, it can be **Go To Start node** reached and _RequestReset_ method called by user at once. To provide each event with this kind of information last function call param is used and it is represented as an array of reset source struct.

## 5. Props on asset and nodes
### Props on Asset
![06_Props_Asset](https://user-images.githubusercontent.com/19683396/183252388-0ff98354-7031-461b-8474-c5514d1f77ff.png)
* _Require Precise Match_ - If true, any mismatched input will reset asset to initial state
* _Is Reset After Time_ - If true, asset will be reset if no any successful steps are made in configured period of time (_Reset After Time _prop)
* _Step From States When Game Paused_ - If true, active states will continue to try stepping further even if Game is paused (**Input Sequence Asset** is stepping by _OnInput_ method call)
* _Tick States When Game Paused_ - If true, active states will continue to tick even if Game is paused (**Input Sequence Asset** is ticking by _OnInput_ method call)
* _Reset sources_ - added for demonstration purpose
### Props on nodes (**Press node**, **Release node**)
![06_Props_Node](https://user-images.githubusercontent.com/19683396/183252391-fa1dcfdc-d623-4a0e-b7f4-06d7c4825707.png)
* _Is Overriding Require Precise Match_ - If true, node will override it's owning asset parameters
* _Is Overriding Reset After Time_ - If true, node will override it's owning asset parameters
* _State Object_ - state context _Object_ param, that is provided by node as function call params for events
* _State Context_ - state context _String_ param, that is provided by node as function call params for events
* _Enter Event Classes_ - events to call when node is entered (parent node is passed)
* _Pass Event Classes_ - events to call when node is passed (_Input Action Events_ are matched to node's ones)
* _Reset Event Classes_ - events to call when node is reset (node is entered and asset is reset)