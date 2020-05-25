primes  =  filterPrime  [ 2 .. ] 
  kde  filterPrime  ( p : xs )  = 
          p  :  filterPrime  [ x  |  x  <-  xs ,  x  `mod`  p  / =  0 ]

``