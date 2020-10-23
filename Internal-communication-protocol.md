This page provides specification of the internal communication protocol, developed for data and flow control commands transfer between [[supervisor|ETL: glossary#supervisor]] and [[worker|ETL: glossary#worker]] of the [[ETL process|ETL: glossary#etl-process]]' [[stages|ETL: glossary#etl-stage]].

# General terms

1. The protocol is used for inter-process communication.
1. The protocol purpose is data transfer and data flow control between two processes: stage supervisor (`S`) and worker (`W`).
1. Connection between `S` and `W` is established by `S` executing `W`'s [[run instructions|ETL: glossary#worker-run-instructions]] (through the `W`'s process standard input (`W-STDIN`) and output streams (`W-STDOUT`)).
1. Protocol elements are:
    * `<marker>` -- single ASCII symbol, never encountered in the transferred data;
    * `<message>` -- raw data (message content), ending with `EOP` (end-of-process) marker;
    * `<batch>` -- group of messages ending with `EOB` (end-of-batch) marker.
1. The `<message>` content format and encode/decode rules are not defined by  the protocol and to be coordinated at the application level.
1. All the `<marker>`s have default values, which can be altered by `S` and passed to the `W` as a part of its run instruction.
1. List of `<marker>`s:
    * `EOM` (end-of-message):
      * can be sent by: `S`, `W`;
      * usage: placed to the stream after the raw data (message content) to indicate the end of the message content;
      * default value: `0x0A` (ASCII `NL` (new  line) character);
    * `EOP` (end-of-process):
      * can be sent by: `W`;
      * usage: placed to `W-STDOUT` after the last message of the `W`'s operation execution result (or by its own , if no messages produced) to indicate that requested operation on data is finished and `W` is ready for the next command;
      * default value: `0x00` (ASCII `NUL` character);
    * `EOB` (end-of-batch):
      * can be sent by: `S`;
      * usage: placed to `W-STDIN` after last message in a group to indicate end the group, passed to `W` for batch processing;
      * default value: `0x17` (ASCII `ETB` (end of transaction block) character);
    * `BNC` (batch-not-complete):
      * can be sent by: `W`;
      * usage: placed to `W-STDOUT` after `EOP` or previous `BNC` to request one more message for batch processing from `S`;
      * default value: `0x11` (ASCII `DC1` (device control one) character).
1. `S` and `W` processes communication scenario depends on the stage's type (E-, T- or L-) and stage's configuration (which is passed by `S` to `W` at start time via `W`'s run instructions).

##  E-stage scenario (plain)

![S-W interaction: E-stage (plain)](https://user-images.githubusercontent.com/10220547/97003242-d5451a80-1543-11eb-8af5-32d02b071669.png)

1. `S`:
    * execute `W`'s run instruction;
    * until `W-STDOUT` is open:
      * read `<message>` from `W-STDOUT`;
      * pass `<message>` downstream (to the next stage);
      * repeat;
    * repeat.
1. `W`:
    * execute "extraction" operation;
    * generate `<messages>` for data flow;
    * write `<messages>` to `W-STDOUT` (one by one);
    * close `W-STDOUT` (exit).

## E-stage scenario (cyclic)

![S-W interaction: E-stage (cyclic)](https://user-images.githubusercontent.com/10220547/97004131-3d483080-1545-11eb-95f7-c528878c7683.png)

1. `S`:
    * send empty `<message>` to (already running) `W` (write to `W-STDIN`) __(*)__

      OR

      send `<message>` with last and current (start and end) offset values to (already running) `W` (write to `W-STDIN`); __(**)__
    * until `EOP` is at `W-STDOUT`:
      * read `<message>` from `W-STDOUT`;
      * pass `<message>` downstream (to the next stage);
      * repeat;
    * repeat.
  
1. `W`:
    * read empty `<message>` from `W-STDIN` __(*)__

      OR

      read `<message>` with start and end offset values; __(**)__
    * execute "extraction" operation;
    * generate `<messages>` for data flow;
    * write `<messages>` to `W-STDOUT` (one by one);
    * write `EOP` to `W-STDOUT`;
    * repeat.
  
__(*)__ Offset managed at `W`'s side (e.g. local storage in standalone version).  
__(**)__ Offset managed at `S`'es side.

## T- and L-stage scenario (single message)

NOTE: *L-stage produces empty transformation result.*

![S-W interaction: T-, L-stage (single message)](https://user-images.githubusercontent.com/10220547/97003991-03772a00-1545-11eb-8a4b-5119f5410585.png)

1. `S`:
    * send `<message>` to (already running) `W` (write to `W-STDIN`);
    * until `EOP` is at `W-STDOUT`:
      * read `<message>` from `W-STDOUT`;
      * pass `<message>` downstream (to the next stage);
      * repeat;
    * repeat.
1. `W`:
    * read `<message>` from `W-STDIN`;
    * process `<message>` (transform it to one, multiple or zero messages / load to final storage);
    * write transformation result message(s) to `W-STDOUT`, if any;
    * write `EOP` to `W-STDOUT`;
    * repeat.

## T- and L-stage scenario (batch processing)

NOTE: *L-stage produces empty transformation result.*


![S-W interaction: T-, L-stage (batch)](https://user-images.githubusercontent.com/10220547/97006861-23105180-1549-11eb-9271-6502d2a28e4c.png)


1. `S`:
    * send `<message>` to (already running) `W` (write to `W-STDIN`);
    * while `BNC` is at `W-STDOUT` __(*)__

      OR

      while number of sent messages is less than `BATCH_SIZE`: __(**)__:
      * IF there are `<messages>` to be processed:
        * write `<message>` to `W-STDIN`;
      * ELSE:
        * write `EOB`;
      * repeat;
    * IF there are `<messages>` to be processed:
      * write `EOB` to `W-STDIN`; __(**)__
    * until `EOP` is at `W-STDOUT`:
      * read `<message>` from `W-STDOUT`;
      * pass `<message>` downstream (to the next stage);
      * repeat;
    * repeat.

1. `W`:
    * until number of read messages is greater then (or equal to) `BATCH_SIZE` OR `EOB` is at `W-STDIN` __(*)__  

      OR

      until `EOB` is at `W-STDIN`: __(**)__
        * read `<message>` from `W-STDIN`;
        * write `BNC` to `W-STDOUT`; __(*)__
        * repeat;
    * process all `<messages>` (transform each to one, multiple or zero messages / load to final storage);
    * write transformation result message(s) to `W-STDOUT`, if any;
    * write `EOP` to `W-STDOUT`;
    * repeat.

__(*)__ Worker-driven batch processing.  
__(**)__ Supervisor-driven batch processing.