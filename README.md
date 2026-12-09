# Distributed Word Indexer (C#)

My final task for the Network Programming course. Several **scanner agents** each read the `.txt` files in a folder, count how often every word appears, and send the results as **JSON over TCP** to a **master server** that collects and prints them.

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)

## How it works

```text
 ScannerA (DirA/*.txt) ──┐
                         ├── JSON over TCP :5000 ──▶ MasterScanner
 ScannerB (DirB/*.txt) ──┘
```

1. `MasterScanner` starts a `TcpListener` on port 5000 and waits for agents.
2. Each agent scans its folder, builds a list of `WordIndexEntry { FileName, Word, Count }` and serialises it with `System.Text.Json`.
3. The agent connects and streams the JSON. The master reads it into a buffer, deserialises it and prints every entry.

## Projects in the solution

| Project | Role |
|---|---|
| `MasterScanner` | TCP server that receives and prints results |
| `ScannerA`, `ScannerB` | Agents that scan a directory and send word counts |
| `Scanner` | Shared scanner logic |
| `Common` | `WordIndexEntry` model shared by all projects |

## Run

```bash
cd ConsoleApp1
dotnet run --project MasterScanner
dotnet run --project ScannerA -- ./DriA
dotnet run --project ScannerB -- ./DirB
```

---

Made by **George Tsertsvadze** · [Portfolio](https://cercva1.github.io) · [LinkedIn](https://www.linkedin.com/in/george-tsertsvadze-9334b8350/)
