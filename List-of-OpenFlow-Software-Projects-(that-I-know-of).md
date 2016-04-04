  <center><h2>List of OpenFlow Software Projects (that I know of)</h2></center>
      <hr/>

<p>(I am trying to keep a running list of all OpenFlow-related software
projects where either the bits or the source are available online.  If
you know of one that I'm missing, please e-mail me and I'll include
it)</p>

<b>Switch Software and Stand-Alone OpenFlow Stacks</b>
<br>
<br>
<p>
<b><a href="http://vswitch.org">Open vSwitch</a></b>: (C/Python) Open vSwitch is a
an OpenFlow stack that is used both as a vswitch in virtualized
environments and has been ported to multiple hardware platforms.  It is
now part of the Linux kernel (as of 3.3). 
</p>

<p>
<b><a href="http://www.openflow.org/wp/downloads/">OpenFlow
Reference</a></b>: (C) The OpenFlow reference implementation is a minimal OpenFlow
stack that tracks the spec.
</p>

<p>
<b><a
href="http://www.pica8.org/solutions/new-software.php">Pica8</a></b>:
(C) An open switch software platform for hardware switching chips that includes an L2/L3
stack and support for OpenFlow.
</p>

<p>
<b><a
href="http://www.openflowhub.org/display/Indigo/Indigo+-+OpenFlow+for+Hardware+Switches">Indigo</a></b>:
(C) Indigo is a for-hardware-switching OpenFlow implementation based on the Stanford reference implementation.

<p>
<b><a
href="http://www.openflow.org/wk/index.php/OpenFlow_1.0_for_OpenWRT">Pantou</a></b>:
(C) Pontou is an OpenFlow port to the OpenWRT wireless environment.
</p>

<p>
<b><a
href="https://github.com/midokura/openfaucet">OpenFaucet</a></b>: (Python)
OpenFaucet is a pure Python implementation of the OpenFlow 1.0.0
protocol, based on Twisted.  OpenFaucet can be used to implement both
switches and controllers in Python.
</p>

<p>
<b><a
href="https://openflow.stanford.edu/fisheye/browse/OpenFlowJ">OpenFlowJ</a></b>:
(Java) OpenFlow stack written in Java. 
</p>

<p>
<b><a
href="https://github.com/TrafficLab/oflib-node">Oflib-node</a></b>:
(Javascript) Oflib-node is an OpenFlow protocol library for Node. It
converts between OpenFlow wire protocol messages and Javascript objects. 
</p>

<p>
<b><a
href="http://hackage.haskell.org/package/nettle-openflow-0.2.0">Nettle</a></b>:
(Haskell) OpenFlow library written in Haskell. 
</p>

<b>Controller Platforms</b>
<br>
<br>

<p>
<b><a
href="http://www.noxrepo.org/support/about-pox/">POX</a></b>: (Python)
Pox as a general SDN controller that supports OpenFlow.  It has a
high-level SDN API including a queriable topology graph and support for
virtualization.  </p>

<p>
<b><a
href="http://openiris.etri.re.kr">IRIS</a></b>: (Java) a Resursive
SDN Openflow Controller created by IRIS Research Team of ETRI.  Our
vision was to create an SDN controller platform with the following
features :
(a) Horizontal Scalability for carrier-grade network
(b) High Availability with transparent failover from failure
(c) Multi-domain support with recursive network abstraction based on
Openflow
</p>

<p>
<b><a
href="http://sourceforge.net/projects/mul/">MUL</a></b>: (C)
MūL, is an openflow (SDN) controller. It has a C based muli-threaded
infrastructure at its core. It supports a multi-level north bound
interface for hooking up applications.  It is designed for performance
and reliability which is the need of the hour for deployment in
mission-critical networks.
</p>

<p>
<b><a
href="http://www.noxrepo.org/support/about-nox/">NOX</a></b>: (C++/Python)  NOX was the
first OpenFlow controller.  
</p>


<p>
<b><a
href="http://jaxon.onuos.org/">Jaxon</a></b>: (Java) Jaxon is a
NOX-dependent Java-based OpenFlow Controller. 
</p>

<p>
<b><a
href="http://trema.github.com/trema/">Trema</a></b>: (C/Ruby)
Trema is a full-stack framework for developing OpenFlow controllers in Ruby and C.
</p>

<p>
<b><a
href="https://openflow.stanford.edu/display/Beacon/Home">Beacon</a></b>:
(Java) Beacon is a Java-based controller that supports both event-based and threaded operation.
</p>

<p>
<b><a
href="http://floodlight.openflowhub.org/">Floodlight</a></b>:
(Java) The Floodlight controller is Java-based OpenFlow Controller. It was forked from the
Beacon controller, originally developed by David Erickson at Stanford.
</p>

<p>
<b><a
href="http://code.google.com/p/maestro-platform/">Maestro</a></b>:
(Java) Maestro is an OpenFlow "operating system" for orchestrating network
control applications.
</p>

<p>
<b><a
href="http://code.google.com/p/nddi/wiki/README">NDDI - OESS</a></b>:
OESS is an application to configure and control OpenFlow Enabled
switches through a very simple and user friendly User Interface.
</p>


<p>
<b><a
href="http://www.osrg.net/ryu/">Ryu</a></b>:
(Python) Ryu is an open-sourced Network Operating System (NOS) that
supports OpenFlow.
</p>


<p>
<b>
<a href="http://garyberger.net/?p=537">NodeFlow</a></b> (JavaScript) NodeFlow is an OpenFlow controller written in pure JavaScript for Node.JS.
</p>

<p>
<b>
<a
href="http://openvswitch.org/cgi-bin/ovsman.cgi?page=utilities%2Fovs-controller.8">ovs-controller</a></b>
(C) Trivial reference controller packaged with Open vSwitch. 
</p>

<b>Special Purpose Controllers</b>
<br>
<br>

<p>
<b>
<a
href="http://sites.google.com/site/routeflow/">RouteFlow</a></b>
RouteFlow, is an open source project to provide virtualized IP routing
services over OpenFlow enabled hardware.  RouteFlow is composed by an
OpenFlow Controller application, an independent RouteFlow Server, and a
virtual network environment that reproduces the connectivity of a
physical infrastructure and runs IP routing engines (e.g. Quagga). 
</p>

<p>
<b>
<a
href="https://openflow.stanford.edu/display/DOCS/Flowvisor">Flowvisor</a></b>
(Java) FlowVisor is a special purpose OpenFlow controller that acts as a
transparent proxy between OpenFlow switches and multiple OpenFlow
controllers. 
</p>

<p>
<b>
<a
href="http://www.openflow.org/wp/snac/">SNAC</a></b>
(C++) SNAC is an OpenFlow controller builton NOX, which uses a web-based policy
manager to manage the network. 
</p>

<p>
<b>
<a
href="http://www.cc.gatech.edu/~sburnett/posts/2010-05-20-resonance-netkit.html">Resonance</a></b>
Resonance is a Network Access Control application built using NOX and OpenFlow. 
</p>


<p>
<b>
<a
href="http://www.openflow.org/wk/index.php/Oflops">Oflops</a></b>
(C) OFlops (OpenFLow Operations Per Second) is a standalone controller
that benchmarks various aspects of an OpenFlow switch. 
</p>


<b>Misc</b>
<br>
<br>

<p>
<b>
<a
href="https://github.com/trustathsh/ironflow">Ironflow</a></b>
ironflow is a IF-MAP client to map the offered data from an
Openflow controller into the MAP-Infrastructure. In addition ironflow
offers the possibility to react on request for Investigation requests
with the blocking of network traffic for the hosts quoted in the
request.</p>

<p>
<b>
<a
href="http://ucb-sts.github.com/sts/">STS</a></b>
SDN Troubleshooting Simulator
</p>

<p>
<b>
<a
href="http://www.openflowhub.org/display/FlowScale/FlowScale+Home">FlowScale</a></b>
FlowScale is a project to divide and distribute traffic over multiple
physical switch ports. FlowScale replicates the functionality in load
balancing appliances but using a Top of Rack (ToR) switch to distribute
traffic.
</p>

<p>
<b>
<a
href="http://code.google.com/p/nice-of/">NICE-OF</a></b>
NICE is a tool to test OpenFlow controller application for the NOX
controller platform.
</p>

<p>
<b>
<a
href="http://www.openflow.org/wk/index.php/OFTestTutorial">OFTest</a></b>
OFTest is a Python based OpenFlow switch test framework and collection
of test cases. It is based on unittest which is included in the standard
Python distribution.
</p>

<p>
<b>
<a
href="http://www.openmirage.org/">Mirage</a></b> Mirage is an exokernel
for constructing secure, high-performance network applications across a
variety of cloud computing and mobile platforms.  Apparently, <a
href="http://www.openmirage.org/blog/announcing-mirage-openflow">it
supports OpenFlow</a>.
</p>

<p>
<b>
<a
href="http://wakame.jp/">Wakame VDC</a></b>
(Ruby) IaaS platform that uses OpenFlow for the networking portion.
</p>

<p>
<b>
<a
href="http://www.openflow.org/wp/gui/">ENVI</a></b>  ENVI is a GUI
framework that was designed as an extensible platform which can provide
the foundation of many interesting OpenFlow-related networking
visualizations.
</p>

<p>
<b>
<a
href="http://www.nsnam.org/">NS3</a></b> (C++/Python) NS3 is a network
simulator. It has <a
href="http://www.nsnam.org/docs/release/3.13/models/html/openflow-switch.html">openflow
support</a> built in to emulate an openflow
environment and also it can be used for real-time simulations.
</p>