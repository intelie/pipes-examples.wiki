
    def grandeza(valor, decimais=0):
      valor#abs > 999999999 ? "${(valor#/1000000000):round(decimais)}B",
        valor#abs > 999999 ? "${(valor#/1000000):round(decimais)}MM",
          valor#abs > 999 ? "${(valor#/1000):round(decimais)}M",
            valor#round(decimais)$;```