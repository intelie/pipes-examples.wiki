Podemos usar o @slice e o @skip+@take

Criei uma função @takenth

    def @takenth(nth):
        @slice n-1, n;

    => [ 1 as line at the end union 2 as line at the end union 3 as line at the end union 4 as line at the end ]
    => @takenth 3

Utilizando @skip + @take

    def @takenth(nth):
        @skip nth-1 => @take 1;
    

