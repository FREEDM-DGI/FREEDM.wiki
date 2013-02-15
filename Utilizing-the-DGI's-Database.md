The DGI generates a significant amount of data when it is run; if a permanent copy of this data is saved, it becomes the DGI's database. By default the data is sent to stderr as the DGI runs, but this is not particularly useful as the data will not be saved. To create the database, redirect stderr when starting the DGI. The following command runs the DGI and redirects stderr to stdout and pipes it to tee, which will save the data to a file named database while also printing it to the screen:

`./PosixBroker 2>&1 | tee database`

The DGI is a real-time system and its correctness depends on its performance. However, the amount of data generated significantly reduces the performance of the system. Were it to be run at full verbosity, it would not operate correctly; for example, our DGI are unable to form groups when running at full verbosity. We generally recommend running the DGI with a global verbosity level of 4 (Status) or 5 (Notice). If greater verbosity levels are desired, a sacrifice in performance must be made (by increasing the timings as explained in [[Configuring Timings]]).

The DGI provides nine levels of data generation:

* 0 - Fatal
* 1 - Alert
* 2 - Error
* 3 - Warn
* 4 - Status
* 5 - Notice
* 6 - Info
* 7 - Debug
* 8 - Trace

There are three methods for adjusting the level of data generation to n:

* Set verbosity=n in freedm.cfg to specify the global verbosity
* Call PosixBroker with --verbose=n to override the global verbosity specified in freedm.cfg
* Override the global verbosity for a particular source file in logger.cfg

Sometimes you will want more data from a particular source file or module. In this case you should utilize logger.cfg. For example, you may want to run Group Management at greater verbosity in order to pick up AYT and AYC response delays, which are printed at level 6 (Info).

The database file is stored in text format, allowing it to be processed by a wide range of existing text processing facilities. We expect grep to be extremely useful for querying the database given its advanced regular expression capabilities and adjustable levels of output context. If you're interested in grabbing AYT response delays, grep the database for "AYT response received" and then format the result to your liking with gawk or copy it directly into a spreadsheet. As there is really no limit to the data processing capabilities already available for text-based data, you can use whatever tools you want to do whatever you want.

You may have been expecting a more sophisticated database format. However, this would be inappropriate considering (a) the performance and resource demands of maintaining data in a more complex format, (b) that the DGI is designed to run in an embedded environment with highly limited computing resources and storage space, and (c) the lack of any defined requirements that cannot be satisfied with a textual database. As previously mentioned, the DGI is a real-time system with strict performance requirements that would be impacted by the overhead of maintaining a more complicated database, so the database must be as simple as possible.