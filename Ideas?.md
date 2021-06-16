Imagine Inline::C but with some conveniences for building out OpenMP powered subroutines.

Assume:
* C language
* Inline::C
* Alien::OpenMP is available and extensible for this purpose

Ideas:
* automatically provide way to make re-read the environment so that `OpenMP::Environment` can be used
* or - auto params for specifying runtime environment