## Pipes code

    def indexof(list, x):
        const(list:enumerate |> map(value, index)):get(x)#;

    def @sortlist(x, *list):
        @sort list:indexof(x);

    WebAccess browser:(Chrome|Firefox|IE10)
        => count() by browser at the end
        => @sortlist browser, 'IE10', 'Chrome', 'Firefox'

[See in action](https://pipes-tutorial.intelie.com/#/01-welcome/def%20indexof(list%2C%20x)%3A%0A%20%20%20%20const(list%3Aenumerate%20%7C%3E%20map(value%2C%20index))%3Aget(x)%23%3B%0A%0Adef%20%40sortlist(x%2C%20*list)%3A%0A%20%20%20%20%40sort%20list%3Aindexof(x)%3B%0A%0AWebAccess%20browser%3A(Chrome%7CFirefox%7CIE10)%0A%3D%3E%20count()%20by%20browser%20at%20the%20end%0A%3D%3E%20%40sortlist%20browser%2C%20'IE10'%2C%20'Chrome'%2C%20'Firefox'%0A%0A%20%20%20%20%0A%0A%20%20%20%20%0A)