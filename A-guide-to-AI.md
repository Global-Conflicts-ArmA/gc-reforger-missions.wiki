## Introduction

When creating COOP or COTVT missions, it is important to have a decent understanding of how the AI of Arma Reforger works.

This guide aims to give you an elementary understanding of how AI operates, of course while simplifying or leaving out many things.

> [!WARNING]
> Be advised that as development of the game continues beyond 1.2, some of the things mentioned may change.

## The basics

It is useful to think about AI on two basic levels - **group** level, and character (**agent**) level.

An AI group consists of multiple spawned characters, usually defined in its character array.

The core purpose of the group is to define a commonly shared goal for all its agents, which then execute individual tasks to accomplish said goal.

> [!IMPORTANT]
> An AI group has three states: **Idle**, **Following orders** (waypoints) and **Autonomous** (combat).

## Waypoints

**Waypoints** are used to define the general behavior of the group.

As indicated before, combat itself is not defined through waypoints, and instead an alternate form of behavior that the AI engages in **over** (meaning while ignoring) waypoints.

Instead, waypoints define non-combat behavior, like moving to a location, seeking out an enemy with the purpose of destroying him in combat, or establishing a defensive perimeter in preparation of combat.

An AI group can only follow one waypoint at a time, remaining ones are waiting in queue until the current one is **completed**.

> [!TIP]
> Waypoints can be assigned to groups, either by name in the entity properties (static waypoints) or at runtime (like using the framework instruction). Waypoint prefabs are found under ArmaReforger/Waypoints/Prefabs.

These are the most important shared attributes of all waypoints:

| Attribute | Explanation |
| ------------- | ------------- |
| **AI Behavior Tree** | BT that defines functionality / logic of the waypoint |
| **AI Behavior Tree Move To** | BT that defines how the AI moves to this waypoint (Move.bt=Run, Patrol.bt=Walk) |
| **Completion Radius** | Radius of the waypoint - note that this radius may be used in different ways depending on the BT |
| **Priority Level** | How important the AI considers executing this waypoint over entering combat |
| **Class-specific attributes** | Waypoints may have additional attributes based on waypoint type |

If you want to learn what a waypoint does, you would open and inspect the specified AI behavior tree. While a single BT rarely defines all behavior related to execution of a waypoint, it should give you a good general overview.

The following table gives a brief description of the most important waypoint prefabs:

| Waypoint Prefab | Description |
| ------------- | ------------- |
| **AIWaypoint_Move** | The group moves into the radius of the waypoint, at running speed |
| **AIWaypoint_ForcedMove** | Same as move, but with maximum priority to always ignore combat |
| **AIWaypoint_Patrol**   | Same as move, but at walking speed |
| **AIWaypoint_Cycle** | The group keeps executing all specified waypoint prefabs in a loop |
| **AIWaypoint_Defend** | Agents spread out and take positions within the radius, also manning turrets |
| **AIWaypoint_Wait** | The group does nothing and waits until the given time has expired |
| **AIWaypoint_Attack** | The group moves to a hostile group or entity **specified by name** with the purpose of destroying it |
| **AIWaypoint_SearchAndDestroy** | The group searches for hostiles within the waypoint radius, then holds it for a given amount of time |
| **AIWaypoint_Scout** | Same as SearchAndDestroy |
| **AIWaypoint_GetInNearest** | The group enters the nearest vehicle and waits for some time |
| **AIWaypoint_GetIn** | The group enters a vehicle specified by name and waits |
| **AIWaypoint_GetOut** | The group dismounts from the current vehicle |

There are several more waypoints, but most of them are either usually unimportant for mission making or very slight variations of already explained waypoints.