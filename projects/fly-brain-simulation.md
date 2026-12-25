# Fly brain simulation · Distributed systems

**TH Köln · Four-person student project · Godot demo and distributed systems design · October–December 2026**

## My contribution · Godot and C#

I built the 3D demo in which a virtual fly moves through a kitchen. I worked on flight control, an orbit camera and an on-screen display so the team could follow the fly's movement.

**How do you tell whether the fly actually avoids obstacles?** Reaching the destination alone isn't enough: the fly could bump into furniture along the way. I improved the flight controller and verified one complete cycle through the targets without touching an obstacle. That result applies to the tested scenario.

I documented two mouse-based target selection tests, provided a startup script and recorded smoke-test results in JSON so teammates could repeat the demo and compare runs.

## Team research question

Can four computers simulate a network faster than one when they have to exchange data at every step? In our project, a virtual fruit fly in Godot gives us a practical way to ask that question: how much time passes between sensing an obstacle and receiving a movement command?

The MaleCNS graph fits in memory on a single machine. That makes a single-machine run a useful baseline. Distributing the work only helps if the time saved on computation outweighs the cost of coordination.

## Proposed architecture

```mermaid
flowchart LR
    G["Godot environment"] -->|Sensor input · SignalR| C["ASP.NET Core coordinator"]
    C -->|Step request · gRPC| W["1–4 workers"]
    W -->|Partial results · gRPC| C
    C -->|Movement command · SignalR| G
```

The coordinator sets the pace of the simulation. Each worker handles one part of the graph. A worker can finish its own calculation quickly and still leave the system waiting for data from another machine.

## What we want to compare

| Partitioning strategy | Question |
| --- | --- |
| Split by neuron ID | How well does a simple split perform? |
| Group by annotated region | Does grouping related nodes reduce communication? |
| Minimize edges across partitions | Does less traffic translate into faster steps? |

## How to judge the result

Our target is **under 50 ms from sensor input to movement command**. This is a design goal, not a measured result.

We plan to measure computation and communication time separately, then compare total step time against the single-machine baseline as we add workers. A shorter computation phase alone would not demonstrate a faster simulation if the agent still waits longer for its next command.

[Back to my profile](https://github.com/mustidon)
