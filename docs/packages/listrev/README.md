# listrev

The listrev package allows us to excercise the basic functioning of DAQ applications, through three simple DAQ Modules that operate on lists of numbers.

In order to run it, setup the runtime environment for the DAQ version you are using.

Then in `drunc-unified-shell` you can boot the example session included in the release with the command `boot config/lrSession.data.xml lr-session`

If you want to modify the example session, you can copy it to your work directory and edit with `dbe_main -f lrSession.data.xml` or your favourite text editor.
   ```
   cp $DUNE_DAQ_RELEASE_SOURCE/listrev/config/lrSession.data.xml .
   ```

## Evaluating the results of a run of the lr-session in the lrSession.data.xml configuration


  * `grep Exiting log_*lr-session_listrev*` will show the reported statistics.

  * The example is targeted at 100 Hz, so the expected number of messages seen by ReversedListValidator should be at least 100 times the run duration.

  * There should be three lists in each message (from the three generators), so it should report 300 times the run duration for the number of lists.

  * Messages are round-robined to the two reversers, so each should see 50*run_duration messages and 150*run_duration lists. They should have approximately equal values for the reported counters.

  * Generators should generate 100*run_duration lists and send all (or almost all) of them.


## Reminder of how listrev systems works



1. The single Validator in the system sends a create-list request to all Generators.  Generators can be configured to create different types of lists, e.g. even numbers vs. random numbers, so it is possible to have different lists created by different Generators for the same request ID.


2. Each Generator creates the requested list and stores it internally for later retrieval.


3. The Validator sends a request for that list to one of the Reversers in the system.


4. The Reverser sends a request for the list to each of the Generators.


5. Each of the Generators sends the requested list to the requesting Reverser.


6. The Reverser receives the lists from the generators, reverses them, stores them locally until all Generators have responded, and then sends the set of them to the Validator.


7. The Validator verifies that each reversed list in each set matches its corresponding original list.

Here is a diagram of the smallest possible listrev system - one module of each type, all running in the same DAQApplication:

<img width="495" height="467" alt="SingleAppListRevSystem" src="https://github.com/user-attachments/assets/b5a7ecf3-80f4-4a3a-9e84-b3f827ee8a62" />



-----

<font size="1">
_Last git commit to the markdown source of this page:_


_Author: bieryAtFnal_

_Date: Thu Dec 17 14:04:44 2026 -0600_

_If you see a problem with the documentation on this page, please file an Issue at [https://github.com/DUNE-DAQ/listrev/issues](https://github.com/DUNE-DAQ/listrev/issues)_
</font>
