This is a dummy service that uses ServiceStack 3.9.71 and NLog 4.2.3 Tested on Mono 4.2.1 this was developed only to reproduce a memory leak issue.

After we updated to the latest version of Mono (4.2.1) our services began to show a continuous increase in memory consumption.

After some profiling and a lot of testing we found out that the problem was on our logging layer. Our logging layer uses NLog async to save different types of logs to different targets.

After some testing we noticed that when we removed the async configuration (wrapper and async=true) the memory leak problem was solved. 

To test this solution compile it and run it on linux / mono (4.2.1) and send a request to begin the memory leak (http://youripaddress:9080/MemoryLeakTest?Test=44) leave it running and observe it with htop or top, you'll see how the memory consumption begins to increase over time, not much but enough for it to be a problem.

To solve the memory leak change the NLog configuration section in the app.config and compile it, or change the NLog configuration section directly to the .exe.config. 

(Original NLog Configuarion with memory leak)

	<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" autoReload="true" internalLogToConsole="true" internalLogLevel="Debug" throwExceptions="true">
		<variable name="service" value="MemoryLeakTest" />
		<variable name="logdir" value="/home/ubuntu/logs/" />
		<targets async="true">
			<target name="asyncFileDebug" xsi:type="AsyncWrapper">
				<target xsi:type="File" name="fileLogDebug" fileName="${logdir}${service}/debug/${machinename}.log" layout="${message}$$" archiveEvery="Hour" archiveNumbering="Date" archiveDateFormat="yyyy-MM-dd-hh" archiveFileName="${logdir}${service}/debug/${machinename}.{#}.log" keepFileOpen="True" concurrentWrites="False" />
			</target>
		</targets>
		<rules>
			<logger name="MemoryLeakTestLog" level="Debug" writeTo="fileLogDebug" />
		</rules>
	</nlog>

(NLog Configuarion with the memory leak fix)

	<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" autoReload="true" internalLogToConsole="true" internalLogLevel="Debug" throwExceptions="true">
		<variable name="service" value="MemoryLeakTest" />
		<variable name="logdir" value="/home/ubuntu/logs/" />
		<targets>
			<target xsi:type="File" name="fileLogDebug" fileName="${logdir}${service}/debug/${machinename}.log" layout="${message}$$" archiveEvery="Hour" archiveNumbering="Date" archiveDateFormat="yyyy-MM-dd-hh" archiveFileName="${logdir}${service}/debug/${machinename}.{#}.log" keepFileOpen="True" concurrentWrites="False" />
		</targets>
		<rules>
			<logger name="MemoryLeakTestLog" level="Debug" writeTo="fileLogDebug" />
		</rules>
	</nlog>

Of course you lose the asynchronous writting feature of NLog, which appears to be buggy on this mono version, but you'll fix the memory leak problem.