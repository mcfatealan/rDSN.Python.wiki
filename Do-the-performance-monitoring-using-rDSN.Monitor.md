This is a simple guide of how to use `rDSN.Monitor` to do the performance monitoring. If you have any question, please contact me via v-chlou@microsoft.com or louchang_new@163.com

***

### Let's start!

Before all, I assume you have already successfully launched `rDSN.Monitor`.

### Performance Tool

#### Node Utility Overview
![](https://raw.githubusercontent.com/mcfatealan/rDSN.Screenshots/master/main.png)
Path: `Overview`

From the main page you could see the system utility at this moment, like cpu usage and memory usage, all the values are updated dynamically. You could check if the system is in the normal state.

Note that the `Solution Wizard` hasn't been finished yet. It will be updated later :D 

#### Table
![](https://raw.githubusercontent.com/mcfatealan/rDSN.Screenshots/master/table.png)

Path: `Beta` - `Table`

`Table` lists all task latency and timeout data, you could get an overview of current state. Check which task is experiencing timeouts.

#### Breakdown
![](https://raw.githubusercontent.com/mcfatealan/rDSN.Screenshots/master/breakdown.png)

Path: `Beta` - `Breakdown`

For some specific task, `Breakdown` shows time spending on each period. For example, in this graph you could see the client queue time takes much of total time. 

In this section you could also see task calling graphs and tasks sharing the same thread (may have resource conflicts).

**Note that for rpc task across machines, the breaking-down could be wrong since it by default uses data from one machine. You should connect to another machine to get the real breakdown.**

#### Sample
Path: `Beta` - `Sample`

**This function is removed temporarily.**

**Note that for rpc task across machines, the samples might miss half since it by default uses data from one machine. You should connect to another machine to get the full data.**

#### Queue

Path: `Beta` - `Queue`

In the normal situations, queue length should be within a very limited range. However, sometimes the queue length will become abnormally long, which comes along with task timeouts. You could check which queue is experiencing jams here.

#### Analyzer
![](https://raw.githubusercontent.com/mcfatealan/rDSN.Screenshots/master/analyzer1.png)

![](https://raw.githubusercontent.com/mcfatealan/rDSN.Screenshots/master/analyzer2.png)

Path: `Tool` - `Analyzer`

`Analyzer` is a powerful tool of monitor, you could choose several counters you're interested and display.

![](https://raw.githubusercontent.com/mcfatealan/rDSN.Screenshots/master/analyzer3.png)

Also you could save and load your counter combinations later.


#### App Folder
![](https://raw.githubusercontent.com/mcfatealan/rDSN.Screenshots/master/appfolder.png)

Path: `AppFolder`

You could directly download latest logs from this page.

### Other Tools

#### Bash
![](https://raw.githubusercontent.com/mcfatealan/rDSN.Screenshots/master/bash.png)

Path: `Tool` - `Bash`

An online simple command line tool for one-sentence system command

#### Config-dump
![](https://raw.githubusercontent.com/mcfatealan/rDSN.Screenshots/master/configdump.png)

Path: `Tool` - `Configuration`

You could check current system's full config at here.