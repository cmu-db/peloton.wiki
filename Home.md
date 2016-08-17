[![Peloton](http://db.cs.cmu.edu/wordpress/wp-content/uploads/2015/11/peloton.jpg)](http://pelotondb.org/)

**Welcome to the Peloton wiki. Please choose your topic from the sidebar on the right.**

## What Is Peloton?

* Peloton is a self-driving in-memory relational DBMS for real-time analytics. 
* It contains domain-specific AI for automatically adapting to evolving real-world workloads. 
* It is designed from the ground up to leverage the characteristics of <a href="https://www.engadget.com/2015/07/28/intel-3d-memory-1000-times-faster/">fast non-volatile memory technologies</a>.
* It can handle both fast ACID transactions and complex analytical queries on the same database. 

## What Problem Does Peloton Solve?

The current trend is to manually tune the DBMS configuration for evolving real-world workloads. This approach requires the database administrator to constantly adapt the DBMS based on the current query workload. The adminstrator needs to understand the subtle interactions between the different knobs exposed by the system to do this kind of black-box tuning. Further, it is often the case that several critical parameters used within the DBMS are not exposed as knobs to the administrator.

Peloton is designed to automate some of the critical tasks performed by the database administrator. Using novel physical design algorithms and domain-specific AI, it can automatically and incrementally adapt the storage layout, access methods, and data placement policy employed inside the DBMS in tandem with workload shifts. 