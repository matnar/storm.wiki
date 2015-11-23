Welcome to the uniroma2-storm wiki!


-------
# Parameters

Distributed Storm introduces new parameters, which can be used through the Storm configuration system thus expressed in **`storm.yaml`**. They are need to enable the distributed scheduler and customize the behaviour of the newly introduce components. 

All the configuration parameters presented in this section are 
=======================================================
 New Storm Parameters (file: storm.yaml) 
=======================================================

--------
 Version: 0.9.3 2015.08.28
 Related article: http://dl.acm.org/citation.cfm?doid=2675743.2776766
--------

Storm manages its setting using the storm.yaml file. We added some new 
options and parameters; all of them are easily identified, thanks
to their prefix which is "adaptivescheduler".

Here, we provide a list of all new added parametes.



1. General setting
----------------------
adaptivescheduler.enabled: true

   General switch on/off setting. It enables the extended version of Storm, which uses 
   the AdaptiveScheduler described by our article (DOI: 10.1145/2675743.2776766)
   Value: true | false
	
   Use with the additional parameter: 
   storm.scheduler: "it.uniroma2.adaptivescheduler.scheduler.BootstrapScheduler"
 


2. Scheduling algorithm
----------------------
adaptivescheduler.initial_scheduler.location_aware: false

   Defines the scheduling algorithm used by the BootstrapScheduler. If this setting is set 
   to true, the used placement strategy is the one described in our article. Otherwise,
   the round robin strategy is used. 
   Value: true | false


adaptivescheduler.just_monitor: false

   Inhibits the behaviour of each AdaptiveScheduler. If this setting is set to true, 
   each distributed scheduler DOES NOT move its executors. 
   Value: true | false

  ***********************************************************************************
  * Note: to fully disable the distributed scheduler and use the ROUND ROBIN
  *   strategy set: 
  *
  *   adaptivescheduler.initial_scheduler.location_aware: false
  *   adaptivescheduler.just_monitor: true
  *
  ***********************************************************************************
  * To properly use our distributed scheduler set: 
  *
  *   adaptivescheduler.initial_scheduler.location_aware: true
  *   adaptivescheduler.just_monitor: false
  *
  ***********************************************************************************
 


3. dQoS_Aware Scheduler: basic parameters
----------------------
adaptivescheduler.space.use_extended_space: false
    If the extended space is used, the (two) latency dimensions are extended with
    a third one. The meaning of the 3rd dimension depends on the following parameter. 
    Value: true | false


adaptivescheduler.space.third.as.utilization: true
    If true the 3rd dimension is the node utilization. If false the 3rd dimension is 
    the node reliability.


adaptivescheduler.space.reliability: 90.0
    XXX: This current version of Storm does not compute the reliability of each node. 
    The reliability of the node is simulated dropping a percentage of the incoming 
    packets, according to the reliability of the node, on each executor. 
    This parameter sets the reliability of the node. 
    Value: double from 0.0 to 100.0

  **** This setting is used for testing purpose only  **** 


adaptivescheduler.space.latency.max: 38.0
adaptivescheduler.space.weight.1: 1.0
adaptivescheduler.space.weight.2: 1.0
adaptivescheduler.space.weight.3: 1.0
    Weights used to compute the distance between object of the multidimensional 
    cost space. See our article for further information.
    Value: double



4. Adaptive Scheduler: Advanced Parameters
----------------------

4.1 QoSMonitor: Vivaldi's algoritm
----------------------
adaptivescheduler.network_space.round.duration: 30
    Time interval (expressed in seconds) between two consecutive 
    execution of the Vivaldi's algorithm
    Value: integer


adaptivescheduler.network_space.alpha: 0.5
    Damping factor used to update the node coordinates. See the Vivald's algorithm 
    for further information: DOI 10.1145/1030194.1015471
    Value: double

adaptivescheduler.network_space.beta: 0.5
    Parameter used by the moving average to updated the local prediction error of 
    the node coordinate. See the Vivald's algorithm for further information.
    Value: double


adaptivescheduler.network_space.server.port: 9110
    Port used by a simple tcp server, which allows the communication between the 
    Vivaldi's entities. 
    Value: integer

  *** Open this port on each node firewall, if any *** 


adaptivescheduler.network_space.confidence_threshold: 0.70
adaptivescheduler.network_space.round_between_publications: 1
    Each node publishes its coordinates on ZooKeeper, if the local prediction
    error is lower then (1 - confidence_threshold). To reduce the communication
    with ZooKeeper, each node waits at least round_between_publications rounds
    between two subsequently pubblications.
    Value (confidence_threshold): double
    Value (round_between_publications): integer



4.2 AdaptiveScheduler (with Pietzuch's alg. parameters)
----------------------
adaptivescheduler.continuous_scheduler.freq.sec: 30
    Time interval (expressed in seconds) between two consecutive 
    execution of the dQoS_Aware scheduler 
    Value: integer


adaptivescheduler.internal.database.port: 3603
    Port used by an internal H2 database. This database is used by the WorkerMonitor
    to compute the exchanged datarate among application operators. 
    Value: integer


adaptivescheduler.continuous_scheduler.force.threshold: 1.0
adaptivescheduler.continuous_scheduler.force.delta: 0.1
    Parameter used by the Pietzuch et al. scheduling algorithm. See their paper
    for further information: DOI 10.1109/ICDE.2006.105
    Value: double


adaptivescheduler.continuous_scheduler.max_exec_per_slot: 4
    Maximum number of executors which can run in a single worker slot. See our
    article for further information. 
    Value: integer

adaptivescheduler.continuous_scheduler.nearest_node.k: 5
    Number of nearest executor retrieved in the physical operator mapping phase
    of the placement algorithm.
    Value: integer

adaptivescheduler.continuous_scheduler.migration_threshold: 0.15
    Threshold for the relative distance. If the relative distance in the cost 
    space between the current node and the new candidate one is lower than this
    threshold, the migration is aborted. See our article for further information. 
    Value: double between 0.0 and 1.0



4.2 WorkerMonitor
----------------------
adaptivescheduler.worker_monitor.enabled: true
    Activate the worker monitor. It computes the exchanged datarate between the 
    application operators. 
    Value: true | false 


adaptivescheduler.worker_monitor.stats.freq.sec: 5
    Time interval (expressed in seconds) between two consecutive execution of the
    WorkerMonitor.
    Value: integer

