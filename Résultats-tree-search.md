# Résultats tree search

## Breadth first, then best first
On peut faire des recherches assez simples qui utilisent un ou 2 robots, l'algorithme fait quelques dizaines milliers d'iterations par seconde.

exemples:
```
AVANT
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

APRES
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
nombre d'iterations: 2378
depth: 4
```
```
AVANT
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

APRES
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
nombre d'iterations: 28702
depth: 5
```


Le but est d'optimiser le nombre d'itérations en modifiant la fonction de score à un hybride entre breadth first et best first

best first puis breadth first est bien plus rapide dans la recherche de solutions : 
```
AVANT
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

APRES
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
nombre d'iterations: 160
depth: 6
```