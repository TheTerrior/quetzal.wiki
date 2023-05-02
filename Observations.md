## Introduction
Over the course of developing the Quetzal, I've made many peculiar observations that I wouldn't have guessed. These range from small epiphanies, to realizing I've been completely misunderstanding how compilers and interpreters work.

### The virtual machine is dynamically typed
The concept of strongly-typed languages only really exists in the compiler, not during runtime. Quetzal, by being free about types and throwing type errors at runtime, allows the creation of dynamically-typed and statically-typed languages that run on the platform. All type-checking is actually done in the compiler, and unless the compiler has a bug there should be no type errors during runtime.