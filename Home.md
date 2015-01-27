AnyDSL is a framework for the rapid development of domain-specific languages (DSLs).  AnyDSL's main ingredient is AnyDSL's intermediate representation [[AIR]].  In contrast to other intermediate representations, AIR features certain abstractions which allow to maintain domain-specific types and control-flow. On these grounds, a DSL compiler gains two major advantages: 

* The domain expert can focus on the semantics of the DSL.  The DSL's code generator can leave low-level details like exact iteration order of looping constructs or detailed memory layout of data types open.  Nevertheless, the code generator can emit AIR code which acts as interchange format.
* The expert of a certain target machine just has to specify the required details once.  These details are linked like a library to the abstract AIR code.  Our analyses and transformations will then optimize the resulting AIR code in a way such that the resulting AIR code appears to be written by an expert of that target machine.

As creating a front-end for some language is a complex and time-consuming endeavor, we offer [[Impala]].  This is an imperative language which features as a basis well-known imperative constructs.  In the future, a DSL developer will be able to hijack Impala such that desired domain-specific types and constructs are available in Impala simply by _declaring_ them. The DSL developer just reuses Impala's infrastructure (lexer, parser, semantic analyses and code generator). He does not need to develop his own front-end. Even more important: The decision how to implement domain-specific details is postponed to the expert of the target machine.

## AnyDSL Documentation

* [Build AnyDSL](build-instructions)
* [Thorin documentation](thorin)
* [Prgramming Guide](programming-guide)
* [Coding Style](coding-style)
* [0.4 release notes](release_0_4)
