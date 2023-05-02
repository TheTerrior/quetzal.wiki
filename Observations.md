Here's a collection of observations I made while developing the Quetzal virtual machine:

###The virtual machine is dynamically typed
The concept of strongly-typed languages only really exists in the compiler, not during runtime. Quetzal, by being free about types and throwing type errors at runtime, allows the creation of dynamically-typed and statically-typed languages that run on the platform. All type-checking is actually done in the compiler, and unless the compiler has a bug there should be no type errors during runtime.