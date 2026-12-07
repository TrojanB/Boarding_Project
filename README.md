# Airport Boarding Simulation

A C++ simulation project that models passenger processing at airport boarding checkpoints. The program compares two queue management strategies: FIFO and Priority Queue.

## Overview

The simulation models passenger arrivals, service stations, flight departure deadlines and passenger priorities.

It allows comparing how different queue management strategies affect passenger waiting times, service efficiency and the number of passengers who miss their flights.

## Features

- **FIFO Queue** – passengers are served in their order of arrival (First In, First Out).
- **Priority Queue** – passengers are served according to their priority:
  - Passengers with disabilities
  - Pregnant passengers
  - VIP passengers
  - Standard passengers
- **Multiple Service Stations** – simulation of seven independent service stations.
- **Flight Deadlines** – passengers who reach a service station after their flight's closing time are marked as late.
- **Passenger Categories** – supports four different passenger types.
- **Statistical Reports** – generates detailed statistics for each strategy and a comparative report.

## Technologies

- C++
- STL (Standard Template Library)
- Object-Oriented Programming
- File I/O

## Project Structure

```text
Boarding_Project/
├── data/       # Input data and generated reports
├── include/    # Header files
├── src/        # Source files
├── generator.cpp
└── program.exe
```

## Reports

After running the program, three reports are generated:

- `wyniki_fifo.txt` – detailed FIFO simulation results.
- `wyniki_priorytet.txt` – detailed Priority Queue simulation results.
- `wyniki_duze.txt` – comparison of both strategies.

The reports include:

- Total number of passengers processed.
- Number and percentage of passengers served on time.
- Number of passengers who missed their flights.
- Average waiting time.
- Maximum waiting time.
- Average waiting time for each passenger category.
- Service station utilization.

## Running the Project

Compile the project using a C++ compiler with C++17 support:

```bash
g++ -std=c++17 src/*.cpp -o BoardingProject
```

Run the executable from the project's root directory:

```bash
./BoardingProject
```

On Windows:

```bash
BoardingProject.exe
```

**Note:** The program reads input files from the `data/` directory, so run it from the project root directory.
