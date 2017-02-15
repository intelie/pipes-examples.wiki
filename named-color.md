A propriedade __color de um evento define a cor daquele grupo no gráfico. A cor é no formato rgbhex (exemplo: #ff00ff)

Podendo definir da seguinte forma:

    Filter => count() as value, group:decode('A', '#f0f0f0', 'B', '#ff00ff') as __color by group every hour

Uma boa prática é definir uma função para centralizar essa atribuição de cor.

    def groupColor(group):
         group:decode('A', '#f0f0f0', 'B', '#ff00ff');

    Filter => count() as value, group:groupColor as __color by group every hour

Outra abordagem é definir um user pipes:

    def @color(group):
         @set group:decode('A', '#f0f0f0', 'B', '#ff00ff') as __color;

    Filter => count() as value by group every hour => @color group


