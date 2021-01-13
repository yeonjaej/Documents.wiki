in gpvms

* initial build

after `mrbsetenv` in the build dir

`setup ninja`

`mrb i -j N --generator=ninja`

* then whenever rebuild,

`ninja install`


+Errors

g++: internal compiler error: Killed (program cc1plus)
-> try reducing N, if you want to build fast use uboonebuild/dunebuild servers 