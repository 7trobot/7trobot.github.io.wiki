Dans le monde de l'embarqué, le C est roi ! Mais plus pour très longtemps, vive [Rust][rust] ;)

Traditionnellement, pour utiliser du matos électronique embarqué, des ["MCU" (microcontroller unit)][mcu], la seule solution consiste à acheter des puces auprès d'un fabriquant, puis à utiliser l'IDE fourni par celui-ci, avec des variations gratuites / payantes / pros etc. Typiquement, au club on utilise des [PIC, produits par Microchip][pic], programmés par le biais de l'IDE [MPLAB X][mplab].

Un microcontrôleur c'est un peu comme un bloc avec un CPU, de la mémoire et quelques entrée-sorties pour interagir avec le monde extérieur. Très similaire avec un ordinateur en fait. Mais la principale différence, c'est que la puissance de calcul et la taille mémoire sont très inférieures. Du coup pas possible de mettre un OS dessus (genre Windows, Mac, Linux, ...), on y charge directement un programme qui va s'exécuter au démarrage du microcontrôleur.

Qui dit très peu de mémoire, dit aussi pas de ramasse-miettes ([GC ou "Garbage Collector"][gc] en anglais). Le ramasse-miettes c'est une fonctionnalité fournie par un langage pour ne pas avoir à gérer sa mémoire soit-même. Ainsi, en Python, Java, JavaScript, OCaml, Haskell, Matlab, Rubis, Go, ... pas besoin d'allouer et de libérer de la mémoire, on peut juste utiliser nos variable sans se soucier de savoir quand elles vont être détruites. Ça a révolutionné la programmation, mais malheureusement c'est aussi incompatible avec de l'embarqué dans des petits microcontrôleurs.

Il nous reste donc principalement les langages suivants: C, C++, Rust et Ada.

[rust]: https://www.rust-lang.org/
[mcu]: https://en.wikipedia.org/wiki/Microcontroller
[pic]: https://en.wikipedia.org/wiki/PIC_microcontrollers
[mplab]: https://en.wikipedia.org/wiki/MPLAB
[gc]: https://en.wikipedia.org/wiki/Garbage_collection_(computer_science)