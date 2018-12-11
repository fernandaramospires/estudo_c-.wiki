O C# faz uma conversão implícita de um tipo "menor" para tipos "maiores". Como por exemplo, de inteiro para double. Já o contrário não é possível, pois há uma perda de dados quando a conversão é feita, ocasionando um "type mismatch" indicando que a instrução  é de tipos incompatíveis. 

Para fazer uma conversão, onde pode ocorrer perda de dados é necessário fazer um type casting. 

Exemplo:

int idadade = (int) 28.0;

No exemplo acima será feito um cast de double para inteiro.




