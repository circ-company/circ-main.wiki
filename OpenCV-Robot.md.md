
## ROS2 Source Code Analysis

Google AI:
```
Source code analysis in ROS 2 ensures code reliability, real-time safety, performance efficiency, 
and adherence to structural design patterns. Because ROS 2 supports multiple languages (C++ and Python)
and relies heavily on a distributed middleware architecture (DDS), code analysis is split into three main categories: 
* Static Analysis 
* Dynamic Analysis
* Performance / 

Message Flow Trace Analysis.
1. Static Code Analysis (Linters & Formatters)Static analysis checks the source code without executing it, 
  ensuring code style compliance, preventing common programming flaws, and predicting race conditions.
  AMENT Linters: The ROS 2 build system, ament, natively integrates tools to run static checks during 
  compilation.ament_lint_auto: Automatically discovers and runs all configured linters for a 
  package.ament_cmake_cppcheck: Leverages Cppcheck to find bugs, undefined behaviors, 
  and memory leaks in C++ code.ament_cmake_flake8 / ament_cmake_pep257:
  Enforces syntax and style guidelines for Python packages.ament_cmake_uncrustify:
  Automatically checks and formats C++ files according to ROS 2 styling guidelines.
  Thread Safety Analysis (TSA): ROS 2 heavily uses Clang's static Thread Safety Analysis.
  You can enable this by adding the -Wthread-safety compiler flag.Developers use macros 
  like RCPPUTILS_TSA_GUARDED_BY(mutex_name) to lock member variables explicitly to a 
  specific std::mutex.Topology Visualization: Specialized tools like ros2grapher statically 
  scan Python source code to map out node topologies, topics, and services without requiring
  a running robot simulator.
2. Dynamic Analysis & Code CoverageDynamic analysis scans code as it executes to catch bugs 
  that static tools miss, such as real-time deadlocks or memory errors.Sanitizers: ROS 2 
  relies closely on LLVM/Clang sanitizers during test execution.ThreadSanitizer (TSan): 
  Used to detect multi-threaded data races and structural deadlocks in complex rclcpp executors.
  AddressSanitizer (ASan): Identifies memory leaks, out-of-bounds access, and use-after-free 
  conditions in C++ nodes.Code Coverage: Tools like gcov and lcov (for C++) or coverage.py (for Python) 
  measure the percentage of the codebase tested by unit tests. 
  This data is continuously verified on the official ROS 2 Build Farm.
3. Latency & Message Flow AnalysisBecause ROS 2 relies on asynchronous nodes, 
  debugging execution lag and message bottlenecks requires system tracing.ros2_tracing: 
  An instrumented framework built on LTTng (Linux Trace Toolkit Next Generation) that 
  captures runtime events across the rcl and rclcpp layers.Data Flow Extraction: 
  Repositories like ros2_latency_analysis extract static code dependencies and 
  correlate them with runtime execution data. This calculates precise 
  end-to-end communication latencies.
  Causal Link Mapping: Tools analyze how message inputs relate to multiple message 
  outputs across distributed nodes, evaluating scheduling bottlenecks inside the ROS 2 executor.
4. Comparison of Analysis MethodsMethod TypePrimary ToolsWhat it CatchesRuntime Overhead
  Static Syntaxcppcheck, flake8, uncrustifyStyle errors, simple leaks, syntax issues
  None (Compile-time)Static ConcurrencyClang TSA (RCPPUTILS_TSA)Unlocked shared variables, 
  race conditionsNone (Compile-time)Dynamic SanitizerThreadSanitizer, AddressSanitizer
  Multi-threaded deadlocks, heap corruptionHigh (Slows execution)Trace Analysisros2_tracing, 
  LTTng, tracetoolsCallback delay, execution bottlenecks
  Extremely Low
```

## Cover from Edge <==> Cloud

## Watchdogs (Everywhere)
* OS
* Manager
* Processes
* Device Interfaces
* Network

## Monitor & Alert
* Activity
* Network Status

## Handling Alerts (Have a plan, analyze over time)

## Physical Try/Catch pattern
* On System Fault, go SAFE

## Remote Restart levels:
* Network (Cache data if disconnected)
* System
* Process
* Module
* Sensors
* Cameras

## SSH Access
* Avoid passwords (esp same for all units)

## Good Camera: OpenMV.io 
* Python Programmable

