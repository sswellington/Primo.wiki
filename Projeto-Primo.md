Este projeto é uma implementação em C# para verificação de números primos.
Conteúdo
*     Instalação
*     Uso
*     Classe PrimoClass
* *         Atributos
* *         Construtor
* *         Métodos
*     Referências

Instalação

    Clone o repositório:

sh

git clone https://github.com/sswellington/Primo.git

    Abra o projeto no Visual Studio e compile.

Uso

    Crie uma instância da classe PrimoClass:

c#

using Primo.Aplication.Class;

var primo = new PrimoClass();

    Use os métodos da classe para verificar se um número é primo ou não:

c#

double numero = 5;
bool resultado = primo.CheckPrimo(numero);

