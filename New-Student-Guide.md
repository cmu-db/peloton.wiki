The following is a guide for new students to get started on the **Peloton** project. 

## Administrative

If you are a student a CMU that is working with our research group, then please complete the following tasks:

1. Ask Andy to add you to the `peloton-dev` mailing list.

2. Ask Andy to add you to CMU-DB Slack channel. There are three channels relevant to the project:
    * `#peloton` -- The main discussion for the project. Post all development related questions here.
    * `#peloton-tf` -- This channel is for the students working on the autonomous components of the system.
    * `#peloton-test` -- This is for discussion about Peloton's testing framework.
    
3. If you need access to the team's testing and development machines, ask <a href="http://www.cs.cmu.edu/~malin199/">Lin Ma</a> to create you an account.

4. If you want a seat in the 9th floor lab (GHC 9022), please email <a href="http://csd.cs.cmu.edu/people/staff/jessica-packer">Jessica Packer</a> (CC Andy) to get a key. Please note that we have a limited number of seats in the lab so not everyone can get a spot. <b>Important:</b> Be sure to return the key before you leave CMU.

## Development Environment

We currently support development of Peloton on both Linux and <a href="https://github.com/cmu-db/peloton/wiki/Develop-and-Debug-with-CLion-on-macOS">Mac OSX</a>. If you are not using either of these, then you need to follow <a href="https://github.com/cmu-db/peloton/wiki/Installation#osxwindows-quick-setup">these instructions</a> to setup a Vagrant VM on your local machine.

1. Fork the Peloton repository into your personal repo. You will do all your development in this fork and submit <a href="https://github.com/cmu-db/peloton/pulls">pull requests</a> to the master branch.

2. Install the Peloton <a href="https://github.com/cmu-db/peloton/tree/master/script/git-hooks">pre-commit hook</a> to run automatic validation before every commit. 

3. Install the <a href="https://github.com/cmu-db/peloton/wiki/Installation#ubuntu-quick-setup">required packages</a> for the system.

## Running the System

1. Build the system using <a href="https://github.com/cmu-db/peloton/wiki/Installation#build-peloton">these instructions</a>.

2. Start the system from the <a href="https://github.com/cmu-db/peloton/wiki/Terminal">command-line</a> and connect to it with the Postgres terminal. 

## Benchmarking

The basic test that you should do for benchmarking the system is to run TPC-C. Our <a href="https://github.com/oltpbenchmark/oltpbench">OLTP-Bench</a> supports Peloton out of the box.

* You can directly invoke OLTP-Bench's command-line interface. See these <a href="https://github.com/cmu-db/peloton/wiki/OLTPBenchmark">instructions</a>.

* Alternatively, you can use our <a href="https://github.com/cmu-db/peloton/tree/master/script/oltpbenchmark/testbed">deployment script</a> for running multiple trials.

## Code Style

A documentation of the preferred coding style for Peloton can be found [here](https://github.com/cmu-db/peloton/blob/master/script/coding_style.md). Please read this guide before starting development.

For students who use Clion, you can set your code style: Settings -> Editor -> Code Style -> C/C++ -> Set from...(upper right corner) -> Predefined Style -> Google. It is really helpful if you want to avoid conflictions from format when you first pull request.

Fortunately, you can run the <a href="https://github.com/cmu-db/peloton/blob/master/script/formatting/formatter.py">formatter script</a> to modify your code format. 

* You can run 
```Shell
python formatter.py --help
```

`EXAMPLE:`
```Shell
python formatter.py -c ../../src/file/to/format.cpp
```