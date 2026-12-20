# ConcurrentTasksExercises

20 C# exercises on async and await, using .NET 8. Each exercise is a separate file with its own namespace and async Main method.

## How to run

Open `ConcurrentTasksExercises.csproj` in Visual Studio. In project properties, under Application > General, choose the startup object (for example, `Exercise01.Program`). Run the project and change the startup object to switch exercises.

From a terminal, build the selected exercise and run it:

```sh
dotnet build -t:Rebuild -p:StartupObject=Exercise01.Program
dotnet bin/Debug/net8.0/ConcurrentTasksExercises.dll
```

Replace `01` with the number of the exercise you want to run. The default startup object is Exercise01.Program.

## Exercises

| # | Exercise | Topic |
|---|---|---|
| 01 | Two Coffees | Task.WhenAll |
| 02 | Breakfast | Concurrent tasks |
| 03 | Still Slow | Start first, await later |
| 04 | Dice for Three Players | Task.WhenAll with results |
| 05 | Weather in Three Cities | Concurrent results |
| 06 | Grading in a Loop | List of tasks |
| 07 | Three Posts at Once | HTTP and JSON |
| 08 | School Week Files | Async file operations |
| 09 | Fastest Pizza | Task.WhenAny |
| 10 | WhenAny Returns a Task | Await the winning task |
| 11 | Timeout | WhenAny and Task.Delay |
| 12 | Download with a Timeout | HTTP timeout |
| 13 | Ticket Check | Async exceptions |
| 14 | Lost Exception | Await inside try/catch |
| 15 | One Fails, the Others Finish | WhenAll and IsFaulted |
| 16 | Which Posts Exist? | HTTP status codes |
| 17 | Await Inside Lock | SemaphoreSlim |
| 18 | Fitting Room | SemaphoreSlim with two slots |
| 19 | Forgotten Release | Release in finally |
| 20 | Safe Log File | Synchronized async file writes |

Exercises 7, 12 and 16 require an internet connection to JSONPlaceholder. Exercises 8 and 20 create files in the application's output directory. Exercises 11, 12 and 13 ask for integer input.

## Verification

All 20 exercises were individually built using .NET SDK 8.0.408 and run against the assignment's expected outputs. The interactive examples were tested with both provided inputs, the dice totals and fitting-room capacity were checked, and Exercise 20 passed five runs with all five log lines present. Timing and random results may vary.
