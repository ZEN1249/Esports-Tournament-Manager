# ERD bazy PostgreSQL

Baza przechowuje dane graczy, drużyn, turniejów i meczów. Skład drużyny łączy graczy z drużyną i wskazuje jej kapitana. Zgłoszenie łączy drużynę z konkretnym turniejem.

Każdy mecz należy do jednego turnieju i jest przypisany do rundy. Po rozegraniu meczu w bazie zapisuje się wynik i zwycięzcę. Powiązanie z następnym meczem określa, gdzie zwycięzca awansuje w drabince.

## Jak czytać diagram

Na diagramie każdy prostokąt oznacza tabelę, a linie pokazują powiązania między tabelami. `PK` to klucz główny, `FK` wskazuje powiązany rekord, a `UK` oznacza pole z unikalną wartością. Na przykład `1` przy turnieju i `0..*` przy meczach oznacza, że jeden turniej może mieć dowolną liczbę meczów, a każdy mecz należy do jednego turnieju.

[Zobacz diagram ERD w PNG](erd.png)
