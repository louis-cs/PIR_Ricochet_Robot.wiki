# Résultats tree search

## Breadth first, then best first
On peut faire des recherches assez simples qui utilisent un ou 2 robots, l'algorithme fait quelques dizaines milliers d'iterations par seconde. Le résultat est le chemin le plus court jusqu'à l'objectif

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

## Update : Best first, then breadth first

best first puis breadth first est bien plus rapide dans la recherche de solutions, mais le résultat n'est pas optimal : 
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
nombre d'iterations: 454
depth: 7
```