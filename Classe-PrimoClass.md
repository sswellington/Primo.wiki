A classe PrimoClass é a principal classe do projeto e implementa a interface IPrimoClass. Ela possui os seguintes atributos, métodos e construtor:
Atributos

    LimiteInferior: Limite inferior do intervalo de números a serem verificados.
    LimiteSuperior: Limite superior do intervalo de números a serem verificados.

Construtor

O construtor da classe PrimoClass inicializa os valores padrão para o limite inferior (0.0) e o limite superior (10^9).

```c#
public PrimoClass()
{
    LimiteInferior = 0.0;
    LimiteSuperior = Math.Pow(10, 9);
}
```

Métodos

    CheckLimiteInferior: Verifica se um número é maior que o limite inferior.
    CheckLimiteSuperior: Verifica se um número é menor que o limite superior.
    CheckNumeroEstaIntervalo: Verifica se um número está no intervalo definido pelos limites inferior e superior.
    CheckPrimo: Verifica se um número é primo ou não.
    ToString: Retorna uma string indicando se o número é primo ou não.

Referências

Este projeto depende das seguintes bibliotecas:

    System
    Primo.Aplication.Domain.Interface
    Primo.Aplication.Domain.Util