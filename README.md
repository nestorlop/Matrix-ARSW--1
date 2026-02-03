# Matrix Game - ARSW

A console game inspired by the Matrix movie, implemented in Go. The objective is to help Neo escape the maze while avoiding Agents and reaching the telephone.

## Description

In this game, you control Neo on an 8x8 board:
- **Neo (N)**: The main character you control
- **Agents (A)**: Enemies that chase Neo
- **Telephone (T)**: The final objective to escape
- **Walls (#)**: Obstacles that block movement

The game ends when Neo is captured by an Agent or successfully reaches the telephone to escape.

## Requirements

- Go 1.25 or higher
- Operating system: Windows, macOS or Linux

## Installation

1. Clone or download this repository:
```bash
git clone https://github.com/tu-usuario/matrix-arsw.git
cd Matrix-ARSW--1
```

2. Verify that you have Go installed:
```bash
go version
```

## Execution

To run the game:

```bash
go run Main.go Game.go Engine.go
```

Or to compile an executable:

```bash
go build -o matrix.exe
.\matrix.exe
```


## Project Structure

- `Main.go` - Entry point of the program
- `Game.go` - Game state logic and main structures
- `Engine.go` - Game engine and turn logic
- `go.mod` - Go modules configuration file

## Technologies Used

- **Go** 1.25.6 - Programming language
- **Console** - Command line user interface

## Author

Developed by Nestor David Lopez Castañeda
