# Repetição

## for

A instrução `for` é utilizada para fazer a repetição de um bloco de código enquanto uma expressão booleana estiver sendo satisfeita.

## Estrutura da instrução for

Uma instrução for é formada por 3 seções, sendo que as 3 são opcionais.

``` C#
for (inicialização; expressão booleana; iteração)
```

Instrução `for` com a 3 seções e corpo
``` C#
for (int i = 0; i < 3; i++)
{
    Console.WriteLine(i);
}
```

Quando uma instrução for não define um corpo `{}` a próxima linha é o corpo da instrução.
``` C#
for (int i = 0; i < 3; i++)
    Console.WriteLine(i);

```
