Na spotkaniu zostały zaprezentowane dotychczasowe ustalenia odnośnie wyobrażenie zespołu na temat achitektury. Niestety zaistniała konieczność poprawienia zaprezentowanego diagramu tak, aby uwzględniał rzeczywiste rozmieszczenie elementów systemu w środowisku rozproszonym. Dodatkowo diagram powinien zostać bardziej doprecyzowany pod względem nazewnictwa poszczególnych elementów.

Ustalone zostało, że wystarczające dla celów projektu będą 2 hosty. 
Host 1 będzie zawierał:
- HBase master
- OpenTSDB
- Headnode Spark

Host 2 będzie zawierał:
- HBase slave
- Worker Spark

Ustalone zostało, że Spark powinien się komunikować z OpenTSDB bez dodatkowych protokołów sieciowych (a zatem nie ma konieczności rozszerzania OpenTSDB o dodatkowy interfejs dla Sparka).

Jako cel na następne zajęcia zostały ustalone:
- spisanie wymagań funkcjonalnych 
- wyspecyfikowanie interfejsów powiędzy poszczególnymi częściami systemu
- poprawienie diagramu architektury
- przygotowanie wstępnej konfiguracji środowiska rozproszonego (OpenTSDB + HBase)
