# Linha de Comando .NET CLI


## dotnet new
Com o comando `dotnet new` é possível criar um projeto inicial baseado em template

* Lista os templates disponíveis para criar projetos

``` #bin
dotnet new -l
```

* Cria um projeto do tipo console com o nome nome-do-projeto

``` #bin
dotnet new console -o nome-do-projeto
```

## dotnet build

* Gerar executável para plataforma windows

``` #bin
dotnet build --runtime win10-x64
```

## dotnet run

* Executa o projeto do diretório atual

``` #bin
dotnet run
```




[Documentação Oficial](https://docs.microsoft.com/pt-br/dotnet/core/tools/?tabs=netcore2x)