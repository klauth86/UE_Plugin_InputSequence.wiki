# Welcome to Input Sequence plugin wiki
Here you can find all basic information about plugin functionality and go through all steps to configure and use it in your own project:
1. Configure **Input Settings** or add **Enhanced Input** assets
2. Configure **Input Sequence Asset**
3. Node classes
4. Configure **Input Sequence Event**
5. Reset requests and reset sources
6. Props on asset and nodes
7. Example

Feel free to contact us:
* Support via Discord - https://discord.gg/TjxHxkwzRb
* Donate to project - paypal.me/ArturKhairullin

## 1. Configure Input Settings or add Enhanced Input assets
Plugin supports both classic **Input Settings** in Project settings and **Enhanced Input** assets in Content browser . Main steps and basic usage stay the same for both Input systems. Plugin is using names to distinguish one Input event from another. Action event is fully defined by its name and event type - Pressed or Released. Axis event is fully defined by its name and current float value.

If you are using Input Settings then go to **Project Settings** and fill _Action Mappings_ and _Axis Mappings_ for your project on **Input** page:

![InputSettings](https://user-images.githubusercontent.com/19683396/189621186-57dd5e50-bdac-4ac7-923a-6b58b680afdb.png)

If you are using **Enhanced Input** then simply create Input Action assets that you want and configure Input Mappings Context with them.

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
| ![StartNode](https://user-images.githubusercontent.com/19683396/189625855-f2a7be92-2286-4a6d-bdcd-e4dacfaf6dd4.png) | **Start node** is entry node of asset. Its primary child nodes are called First Layer Nodes (FLN). Each node of asset except FLN and entry node has only one FLN parent. There is no other responsibilities for this node. **Start node** can not be deleted or copied. |
| ![PressNode](https://user-images.githubusercontent.com/19683396/189625953-eb48e526-611f-40f3-a9af-c2e7ef026308.png) | **Press node** is base to build logic around _Input Action_ events and their sequences. You can add new _Input Action_ to this node by clicking on ![05_Button_Add](https://user-images.githubusercontent.com/19683396/183251014-401d3d89-df81-4c64-8078-a1b55980cc2d.png) button. If you need to remove already added _Input Action_ from this node just click on ![05_Button_Remove](https://user-images.githubusercontent.com/19683396/183251037-38020975-b187-4037-9742-faabc633d05f.png) button. Every added _Input Action_ on **Press node** supports two modes: **CLICK** mode (is default one) and **HOLD** mode. When **Press node** goes to **HOLD** mode for one of _Input Actions_ added to it then corresponding **Release node** is created and connected automatically. When **Press node** goes back to **CLICK** mode corresponding **Release node** is destroyed. Click on ![05_Button_Toggle](https://user-images.githubusercontent.com/19683396/183251084-d4704318-bae8-4199-a360-a21595496831.png) button to toggle between this two modes. **Press node** is one of INPUT NODES and contains props that will be described further in **Props** paragraph. |
| ![ReleaseNode](https://user-images.githubusercontent.com/19683396/189626025-36aa1e1d-ab65-4c17-9a7b-d20666d7e83d.png) | **Release node** is paired node for one of _Input Actions_ added on **Press node** and toggled to **HOLD** mode. **Release node** is one of INPUT NODES and contains props that will be described further in **Props** paragraph. **Release node** can not be deleted or copied separately from corresponding **Press node**. |
| ![AxisNode](https://user-images.githubusercontent.com/19683396/189626134-08f9d93f-101a-43cc-b6a6-f2ae28383915.png) | **Axis node** is base to build logic around _Input Axis_ events and their sequences. This node is passed depending on current axis value and two thresholds that can be set for each _Input axis_ added to it. **Axis node** is one of INPUT NODES and contains props that will be described further in **Props** paragraph. |
| ![HubNode](https://user-images.githubusercontent.com/19683396/189626378-2deadb7f-aa80-47a0-ac2c-211e827a9f3d.png) | **Hub node** is a router. It allows you to split one execution path into several branches. With it you can construct many combos in one asset. You can add new branch to it by clicking on ![05_Button_Add](https://user-images.githubusercontent.com/19683396/183251014-401d3d89-df81-4c64-8078-a1b55980cc2d.png) button. If you need to remove already added branch just click on ![05_Button_Remove](https://user-images.githubusercontent.com/19683396/183251037-38020975-b187-4037-9742-faabc633d05f.png) button. |
| ![GoToStartNode](https://user-images.githubusercontent.com/19683396/189626549-1bd74c96-4c72-416d-85c8-ad8a7ad18ae4.png) | **Go to Start node** is this node resets all active nodes, that have the same FLN parent as it has. This node can help if you have many branches for one FLN node and you want reset them all. |

## 4. Configure Input Sequence Event

**Input Sequence Event** is abstract blueprintable class that is supposed to be parent class for C++ or BP subclasses. There is no need to create instances of this class or its subclasses, because all execution is going through default object. You can use **Input Sequence Event** subclasses on each INPUT NODE when node is entered, passed or reset (see node props). During callback execution you can provide two contexts - STATE context and CALLING context. Every INPUT NODE has one _Object_ prop and one _String_ prop. With them you can define so called STATE context of current INPUT NODE for callbacks (see **Input Sequence Event** _OnExecuteByClass_ method signature). In a very same way object that is using **Input Sequence Asset** (CALLING OBJECT) can pass one _Object_ param and one _String_ param (see **Input Sequence Event** _OnExecuteByClass_ method signature). With them you can define so called CALLING context. STATE context and CALLING context can help you to implement almost any logic that is needed.

To configure logic for created subclass of **Input Sequence Event** simply override _NativeOnExecute_ method in C++ or _OnExecute_ method in BP:

![InputSequenceEvent](https://user-images.githubusercontent.com/19683396/189636205-627898a2-f691-4f63-85b5-2af2ffe19ee9.png)

## 5. Reset requests and reset sources
INPUT NODES can be reset for one or several purposes. This reset requests can be EXTERNAL and INTERNAL. 

EXTERNAL reset request is **Input Sequence Asset** _RequestReset_ method call from any external _Actor_ or _Object_.

INTERNAL reset request is a call from INPUT NODE or **Go To Start node**. Here is full list of INTERNAL reset sources:

* TIMER: INPUT NODE is reset if it has active _Is Reset After Time_ (is **true** on asset or overriden by node) and no any _Input_ events were received in corresponding time interval
* MISMATCH: INPUT NODE (except **Axis node**) is reset if it has active _Require Precise Match_ (is **true** on asset or overriden by node) and mismatched _Input_ events were received
* GO TO START: when **Go To Start node** is reached it resets all active nodes, that have the same FLN parent as it has

In common case there can be several reset requests in one moment. For example, it can be **Go To Start node** reached and external user reset requested at once. Every call of **Input Sequence Asset** _OnInput_ method generate information about all reset requests collected for this input processing, so you can pass this kind of information for every callback as param (see **Input Sequence Event** _OnExecuteByClass_ method signature).

## 6. Props on asset and nodes
### Props on Asset
![Props_Asset](https://user-images.githubusercontent.com/19683396/189642449-621f0ff7-17b7-4c80-bdb6-626c896b0687.png)
* _Require Precise Match_ - If true, any mismatched input will reset all active nodes of this asset (except overrides and **Axis node**)
* _Is Reset After Time_ - If true, no actual _Input_ events within configured time interval will reset all active nodes of this asset (except overrides)
* _Reset After Time_ - set up time interval that will be used
* _Step From States When Game Paused_ - If true, active states will continue to try stepping further even if Game is paused (**Input Sequence Asset** is stepping by _OnInput_ method call)
* _Tick States When Game Paused_ - If true, active states will continue to tick even if Game is paused (**Input Sequence Asset** is ticking by _OnInput_ method call)

### Props on **Press node**
![Props_PressNode](https://user-images.githubusercontent.com/19683396/189643642-7b60437c-8fd4-418a-8654-d8c77b4de2b3.png)
* _Is Overriding Require Precise Match_ - If true, node will override corresponding asset parameters
* _Require Precise Match_ - override value
* _Is Overriding Reset After Time_ - If true, node will override corresponding asset parameters
* _Is Reset After Time_ - override value
* _Reset After Time_ - override value
* _State Object_ - state context _Object_ param, that is provided by node as function call params for events
* _State Context_ - state context _String_ param, that is provided by node as function call params for events
* _Enter Event Classes_ - events to call when node is entered (parent node is passed)
* _Pass Event Classes_ - events to call when node is passed (_Input Action Events_ are matched to node's ones)
* _Reset Event Classes_ - events to call when node is reset (node is entered and asset is reset)

### Props on **Release node**
![Props_ReleaseNode](https://user-images.githubusercontent.com/19683396/189644128-1fcbe3fb-e9d0-4a1a-9f07-0eb521784487.png)
* _Is Overriding Require Precise Match_ - If true, node will override corresponding asset parameters
* _Require Precise Match_ - override value
* _Is Overriding Reset After Time_ - If true, node will override corresponding asset parameters
* _Is Reset After Time_ - override value
* _Reset After Time_ - override value
* _State Object_ - state context _Object_ param, that is provided by node as function call params for events
* _State Context_ - state context _String_ param, that is provided by node as function call params for events
* _Enter Event Classes_ - events to call when node is entered (parent node is passed)
* _Pass Event Classes_ - events to call when node is passed (_Input Action Events_ are matched to node's ones)
* _Reset Event Classes_ - events to call when node is reset (node is entered and asset is reset)

### Props on **Axis node**
![Props_AxisNode](https://user-images.githubusercontent.com/19683396/189644313-71eeb7ad-9bf6-4bff-ad87-512b5314d0cc.png)
* _Is Overriding Reset After Time_ - If true, node will override corresponding asset parameters
* _Is Reset After Time_ - override value
* _Reset After Time_ - override value
* _State Object_ - state context _Object_ param, that is provided by node as function call params for events
* _State Context_ - state context _String_ param, that is provided by node as function call params for events
* _Enter Event Classes_ - events to call when node is entered (parent node is passed)
* _Pass Event Classes_ - events to call when node is passed (_Input Action Events_ are matched to node's ones)
* _Reset Event Classes_ - events to call when node is reset (node is entered and asset is reset)

## 7. Example
![Example](https://user-images.githubusercontent.com/19683396/189662940-d3554a23-8e21-4f91-93b7-94f906c45378.png)
