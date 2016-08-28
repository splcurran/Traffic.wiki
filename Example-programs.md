###Prime tester
```
  ###
1 @ #
###?#########
#   !?0! <2?@ 0
# #=##>###!##
# # ## #   #
# # ##1# ###
# # ##+#   #
# # ## ###=####
# #  ? % !2=D0@ 0
# ####!###?####
# #### # #@#
# ####?#
#    >0#  1
######!#
  0 @2 #
    ####
```
Tests if an input number is prime. Essentially it takes in an integer through input, and checks if it's 2. If it is, outputs 1. Otherwise, it tries to mod 2, then 3, then 4, etc, until the number it's modding by is equal itself. If any of the mods return 0, it exits and prints 0. If none of the mods are 0 until it's counted up to itself, it exits and prints 1.