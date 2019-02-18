This page gives a short overview of the current Maven artifacts of AutomataLib. It has been generated from the current POM descriptions. For a more thourough overview, please visit the [AutomataLib Maven Site](https://learnlib.github.io/automatalib/maven-site/latest/).

***

* **automata-parent**: 
        A fully generic library for automata, graphs, and models, written in Java.
        This is the parent artifact which does not have any source code. Please refer to the
        "modules" page for more detailed documentation on the single library artifacts.
    
  * **automata-adapters-parent**: 
        Common parent metaproject for various adapters, i.e., wrapper class that allow to
        treat automaton or graph models from other software libraries as AutomataLib automata
        or graphs.
    
    * **automata-brics**: 
        This artifact contains adapter classes for treating the Automaton objects from the
        BRICS library (http://www.brics.dk/automaton) as AutomataLib models.
    
  * **automata-api**: 
        This artifact contains the API of AutomataLib, which mainly consists of interfaces
        for the various concepts and automaton models supported by the AutomataLib core.
        In addition to that, it also defines some fundamental classes for dealing with
        words of symbols.
    
  * **automata-archetypes-parent**: 
        Parent metaproject for archetypes that facilitate getting started with AutomataLib.
    
    * **basic**: 
        The basic archetype, which provides preconfigured dependencies for the basic usage of AutomataLib.
    
    * **complete**: 
        The complete archetype, which provides preconfigured dependencies on all artifacts of AutomataLib.
    
  * **automata-build-parent**: 
        A utility artifact, that defines certain plugin executions for the build process. May be used to define
        dependencies on the "build-tools" artifact without introducing cyclic dependencies with the general parent.
    
  * **automata-build-tools**: Tools and resources required for building AutomataLib
  * **automata-commons-parent**: 
        Common parent metaproject for various small Java libraries which are required by AutomataLib,
        but are not specific to AutomataLib itself (i.e., are not or only indirectly related to
        modeling automata and graphs).
    
    * **automata-commons-util**: 
        Basic utility library containing several useful classes (e.g., a Pair class) to ease
        everyday programming.
    
    * **automata-commons-smartcollections**: 
        This library provides efficient implementations for various collection data structures
        (esp. linked lists and priority queues), which have very insufficient implementation in
        the Java Collections Foundations that makes it hard or even impossible to exploit their
        efficiencies.
    
  * **automata-core**: 
        The core artifact of AutomataLib. This library contains concrete implementations for many
        of the automaton model interfaces defined in the API artifact, as well as abstract
        base classes that facilitate implementing new automaton model classes. Note that
        concrete algorithms (traversal, reachability analysis etc.) are not in the scope of this
        artifact.
    
  * **automata-distribution**: 
        An artifact that aggregates all other artifacts of AutomataLib to produce an Uber-JAR that can be used in
        non-maven environments. Likewise, this single artifact may be used in maven-aware environments to declare a
        dependency on all AutomataLib artifacts.
    
  * **automata-examples**: 
        A collection of various small example applications that illustrate several use cases
        of AutomataLib.
        *Note:* This artifact is not intended as a library, but only exists for educational
        purposes. No artifacts are deployed for this module.
    
  * **automata-incremental**: 
        A library for incremental automata construction. This artifact contains algorithms
        for incrementally constructing DFAs (both prefix-closed and non-prefix-closed) and
        Mealy machines from a finite, incrementally growing set of example inputs/outputs.
    
  * **automata-modelchecking-parent**: AutomataLib model checking libraries.
    * **automata-modelchecking-ltsmin**: LTSmin Model Checker
  * **automata-util**: 
        This artifact provides various common utility operations for analyzing and manipulating
        automata and graphs, such as traversal, minimization and copying.
    
  * **automata-serialization-parent**: Serialization parent metaproject for various (de-)serialization methods.
    * **automata-serialization-core**: Generic automata serialization core
    * **automata-serialization-aut**: (De-)Serializers for the AUT Format
    * **automata-serialization-dot**: Serializers for the DOT Format
    * **automata-serialization-etf**: Serializers for LTSmin's Enumerated Table Format
    * **automata-serialization-fsm**: Deserializers for the Finite State Machine format
    * **automata-serialization-saf**: (De-)Serializers for the Simple Automaton Format
    * **automata-serialization-taf**: (De-)Serializers for the Textual Automaton Format
    * **automata-serialization-learnlibv2**: (De-)Serializers for the legacy LearnLibV2 format
  * **automata-visualization-parent**: Automata and Graph visualization libraries.
    * **automata-dot-visualizer**: 
        This artifact contains a visualization implementation for the GraphVIZ DOT (http://www.graphviz.org/) tool.
    
    * **automata-jung-visualizer**: Visualizer using the Java Utility for Networks and Graphs
