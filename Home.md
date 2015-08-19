# iBench Wiki

* [Description of the Configuration File Format](ConfigurationFile)
* [User Defined Primitives (UDPs)](udp)
* [Metadata Generator Output](output)

## Repository Structure

We have several branches and tags in this this repository:


* branch **master** main development branch for workable solutions. For experimental stuff create a new branch or work on the appropriate existing branch 

* tag **SIGMOD-Linearization-Experiments-Version** - source code we produced to evaluate our Linearization Algorithms (Arocena et al., Value Invention in Data Exchange, SIGMOD 2013).

* branch **2525-Mehrnaz** - source code we are enhancing to evaluate MapMerge 

* branch **FDdataGen** - for developing the datagenerator that obeys FDs

### iBench 2525 Mehrnaz

We would like to use MapMerge to produce a comprehensive evaluation of MapMerge. Next we outline some of our to-do tasks.

* (1) Source Reuse Feature: elicit current source reuse rules, and plan enhancements.

* (2) Target Reuse Feature: this feature is necessary to produce MapMerge scenarios, such as the one described in Figure 1 of Alexe et al. VLDB 2012.

* (3) MAP Job input language

* (4) Generation of data instances. We may be able to generate ToXgene as for MapMerge we don't need to generate functional dependencies.

* (5) Can we produce targe data by using Clio's data exchange engine?

* (6) Evaluate the quality of target data instances by using a different similarity measure, such as the one proposed by Spicy+.

* (7) Mapping constraints with constants. MapMerge covers user-defined filters such as addr = 'NY'. Can we generate these in iBench?

