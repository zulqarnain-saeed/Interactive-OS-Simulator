# Interactive Operating System Simulator

A C++ educational application that models selected operating-system concepts through an interactive command-line interface. The project demonstrates how object-oriented classes can represent processes, CPU scheduling, memory allocation, devices and file-system operations.

**Project context:** Object-Oriented Programming coursework.

## Features

| Component | Simulated behavior |
| --- | --- |
| Process management | Create processes and inspect process states |
| CPU scheduling | First Come First Served (FCFS) and priority scheduling |
| Memory management | Allocate, release and view memory blocks |
| Device management | Track simulated devices and request queues |
| File system | Perform virtual file and directory operations |
| System clock | Advance simulation time and coordinate updates |

The application models these concepts; it does not manage the host operating system's actual processes, RAM or devices.

## Technologies

C++, Object-Oriented Programming (encapsulation, inheritance and polymorphism), Standard Template Library (STL), console input/output.

## Build and run

**Prerequisite:** G++ or another compatible C++ compiler.

Compile the C++ translation units from the repository root:

```bash
g++ -std=c++11 *.cpp -o OSSimulator
./OSSimulator
```

On Windows, run `OSSimulator.exe`. The current entry-point file is named **`main11.cpp`**.

## Source organization

- `main11.cpp` — application interface and main simulator
- `Process.h/.cpp` — process representation
- `Scheduler.h/.cpp`, `FCFSScheduler.h/.cpp`, `PriorityScheduler.h/.cpp` — scheduling
- `MemoryManager.h/.cpp`, `MemoryBlock.h/.cpp` — memory modeling
- `DeviceManager.h/.cpp` — device simulation
- `FileSystem.h/.cpp` — simulated file operations
- `SystemClock.h/.cpp` — simulation clock

## Example workflow

1. Launch the simulator.
2. Create processes with execution and memory requirements.
3. Select FCFS or priority scheduling.
4. Run simulation cycles and observe states.
5. Inspect memory and simulated devices.
6. Explore file-system features.

## Scope and possible extensions

This is a classroom simulator and not an operating system, virtual machine or hardware controller. Additional scheduling policies, automated tests, logging, persistence and a graphical interface would be natural extensions.

## License

See [LICENSE](./LICENSE).
