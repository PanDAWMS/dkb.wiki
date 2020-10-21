<dl>
  <dt><a name="control-symbol">Control symbol</a></dt>
  <dd>ASCII symbol used for flow control (see [[Internal communication protocol]] specification).</dd>

  <dt><a name="codata-flow">Data flow</a></dt>
  <dd>Sequence of <i><b><a href="#message">messages</a></b></i>, produced by the <i><b><a href="#e-t-l-stage">E-stage</a></b></i> and passing through all <i><b><a href="#e-t-l-stage">T-stages</a></b></i> till the <i><b><a href="#e-t-l-stage">L-stage</a></b></i>.</dd>

  <dt><a name="dataflow-topology">Dataflow topology</a></dt>
  <dd>Shape of the <i><b><a href="#data-flow">data flow</a></b></i> from the <i><b><a href="#main-source">main source</a></b></i> to the <i><b><a href="#final-storage">final storage</a></b></i>.</dd>

  <dt><a name="etl-stage">ETL module, stage</a></dt>
  <dd>Logical unit of the <i><b><a href="#etl-process">ETL process</a></b></i>, implementing single operation on the <i><b><a href="#data-flow">data flow</a></b></i> (extraction, transformation, load). Consists of <i><b><a href="#supervisor">supervisor</a></b></i> and <i><b><a href="#worker">worker</a></b></i>.</dd>

  <dt><a name="etl-process">ETL process, Dataflow</a></dt>
  <dd>Combination of independent <i><b><a href="#etl-stage">modules</a></b></i>, or <i><b><a href="#etl-stage">stages</a></b></i>, orchestrated into a <i><b><a href="#dataflow-topology">dataflow topology</a></b></i> connecting the <i><b><a href="#main-source">main source</a></b></i> and <i><b><a href="#final-storage">final storage</a></b></i>. Its purpose is to monitor the <i><b><a href="#main-source">main source</a></b></i> for presence of new/updated data and push them into the <i><b><a href="#final-storage">final storage</a></b></i> in a transformed -- prepared for the further usage -- view.</dd>

  <dt><a name="e-t-l-stage">E-, T-, L-stage</a></dt>
  <dd><i><b><a href="#etl-stage">ETL stage</a></b></i>, responsible for corresponding ETL operation (extraction, transformation or load).</dd>

  <dt><a name="final-storage">Final storage</a></dt>
  <dd>Storage, indexing and access system for integrated representation of objects of interest, produced by the <i><b><a href="#etl-process">ETL process</b></i>.</dd>

  <dt><a name="main-source">Main (primary) source</a></dt>
  <dd>One of the original metadata sources, containg update mark attribute of the object(s) of interest <i>(preferrable -- in a queryable form)</i>.</dd>

  <dt><a name="message">Message</a></dt>
  <dd>Object of interest metadata in a pre-defined format (e.g. JSON), possibly containing service fields and ending with a <i><b><a href="#control-symbol">control symbol</a></b></i> <code>EOM</code> (end-of-message).</dd>

  <dt><a name="secondary-source">Secondary source</a></dt>
  <dd>One of the original metadata sources, used to get addintional information of the object of interest by the object's ID.</dd>

  <dt><a name="supervisor">Supervisor</a></dt>
  <dd>Stage component responsible for <i><b><a href="#data-flow">data flow</a></b></i> control: read from and write to the flow, mark data in the flow as processed, etc. Can have same implementation for all stages of the same type (E-, T-, L-type stages).</dd>

  <dt><a name="topology-description">Topology description</a></dt>
  <dd>Contains list of the <i><b><a href="#etl-stage">ETL stages</a></b></i>, their start instructions and linking scheme (which stage's output is which stage's input).</dd>

  <dt><a name="worker">Worker</a></dt>
  <dd>Stage component responsible for case-specific operations on data: querying external metadata source (<i><b><a href="#main-source">main</a></b></i> or <i><b><a href="#secondary-source">secondary</a></b></i>), transformation or pushing the processing results to the <i><b><a href="#final-storage">final storage</a></b></i>. Usually has an individual implementation for each case-specific operation, but some workers can be reused in similar situations (e.g. in case of format conversion stage).</dd>

  <dt><a name="worker-run-instructions">Worker run instructions</a></dt>
  <dd>Instruction on how to run given <i><b><a href="#worker">worker's</a></b></i> instance (e.g. command line).</dd>
</dl>