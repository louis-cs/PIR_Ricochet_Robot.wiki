# Tree search results

## Breadth-first, then best first

We can simulate pretty simple paths using one or two robots, where the algorithm does a few tens of thousands of iterations per second. The result is the shortest path to the goal.

examples:
```
BEFORE
##################################
#         |                 |    #
#_                   y           #
#      _|                  _|    #
#                    _|        𝕣 #
#          _                     #
#           |      _|            #
#              _ _    |_         #
#        _    |   |        g     #
#       |     |_ _|    _         #
#                       |        #
#   |_                 _         #
#_           _|         |        #
#      _|  _                     #
#         |         |_         _ #
#    b         _|      𝔾|        #
#     |             |            #
##################################
distanceToObjective: 3

AFTER
##################################
#         |                 |    #
#_                   y           #
#      _|                  _|    #
#                    _|        𝕣 #
#          _                     #
#           |      _|            #
#              _ _    |_         #
#        _    |   |              #
#       |     |_ _|    _         #
#                       |        #
#   |_                 _         #
#_           _|         |        #
#      _|  _                     #
#         |         |_         _ #
#    b         _|      𝕘|        #
#     |             |            #
##################################
distanceToObjective: 0
iterations: 2378
depth: 4
```
```
BEFORE
##################################
#  y      |               |      #
#   |_                           #
#_                        |_     #
#                      _       _ #
#                     |          #
#                      _ b       #
#        _     _ _      |  _|    #
#    g    |   |   |  _           #
#             |_ _|   |          #
#                      _         #
#      _|             |  _       #
#_                      |        #
#  _     _          |_   _       #
# |G   r|        _        |    _ #
#               |    _|          #
#         |             |        #
##################################
distanceToObjective: 2

AFTER
##################################
#  y      |               |      #
#   |_                           #
#_                        |_     #
#                      _       _ #
#                     |          #
#                      _ b       #
#        _     _ _      |  _|    #
#         |   |   |  _           #
#             |_ _|   |          #
#                      _         #
#      _|             |  _       #
#_                      |        #
#  _     _          |_   _       #
# |g    |        _        |    _ #
#               |    _|          #
#r        |             |        #
##################################
distanceToObjective: 0
iterations: 28702
depth: 5
```


Our goal is to optimize the number of iterations by modifying the scoring function to a hybrid between breadth-first and best first

## Update : Best first, then breadth first

best first puis breadth first est bien plus rapide dans la recherche de solutions, mais le résultat n'est pas optimal : 
Best first then breadth-first is much quicker in its solution finding, but the result is not optimal:
```
BEFORE
##################################
#     |               |          #
#                      _         #
# |_                    |        #
#     |_     _  |_   _           #
#_       𝔹|   |     |            #
#        _             y   b   _ #
#         |    _ _    |_         #
#             |   |              #
#  _          |_ _|       |_     #
#   |                            #
#_      |_           _|          #
#                  _        |_   #
#      r            |            #
#               |_             _ #
#                                #
#    g|             |            #
##################################
distanceToObjective: 3

AFTER
##################################
#     |               |          #
#                      _         #
# |_                    |        #
#     |_     _  |_   _           #
#_       𝕓|   |     |            #
#y       _                     _ #
#         |    _ _    |_         #
#             |   |              #
#  _          |_ _|       |_     #
#   |                            #
#_      |_           _|          #
#                  _       g|_   #
#      r            |            #
#               |_             _ #
#                                #
#     |             |            #
##################################
distanceToObjective: 0
iterations: 160
depth: 6
```
```
##################################
#           |         |    _     #
#                           |  𝕘 #
#                          _     #
#    _|  _|  _|     |_      |    #
#                _               #
#_     _          |         |_   #
#     |        _ _       _       #
#             |   |       |r     #
#             |_ _|      _       #
#                         |      #
#      _             𝔾|          #
#b    |   |_                   _ #
#                       |_       #
#_                               #
#y          |_                   #
#       |                   |    #
##################################
distanceToObjective: 4

##################################
#           |         |    _     #
#                           |  _ #
#                          _     #
#    _|  _|  _|     |_      |    #
#                _               #
#_     _          |         |_   #
#     |        _ _       _       #
#             |   |       |    r #
#             |_ _|      _       #
#                         |      #
#      _             𝕘|          #
#b    |   |_                   _ #
#                       |_       #
#_                               #
#y          |_                   #
#       |                   |    #
##################################
distanceToObjective: 0
iterations: 454
depth: 7
```