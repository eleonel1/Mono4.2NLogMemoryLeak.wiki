This is a dummy service that uses ServiceStack 3.9.71 and NLog 4.2.3 Tested on Mono 4.2.1 this was developed only to reproduce a memory leak issue.

After we updated to the latest version of Mono (4.2.1) our services began to show a continuous increase in memory consumption.

After some profiling and a lot of testing we found out that the problem was on our logging layer. Our logging layer uses NLog async to save different types of logs to different targets.

After some testing we noticed that when we removed the async configuration (wrapper and async=true) the memory leak problem was solved. 