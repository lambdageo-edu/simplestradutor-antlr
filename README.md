# simplestradutor-antlr

Exemplo do tradutor simples do livro do Dragão (Aho et al.), expandido e feito com [ANTLR](https://www.antlr.org/): as ações semânticas da gramática traduzem expressões, `let` e `print` para uma linguagem de pilha (`push`, `pop`, `add`, `sub`, `print`) no estilo da VM do nand2tetris.

## Exemplo

A entrada `input.si`:

```
let a = 42 + 5 - 8;
let b = 56 + 8;
print a + b + 6;
```

vira:

```
push 42
push 5
add
push 8
sub
pop a
push 56
push 8
add
pop b
push a
push b
add
push 6
add
print
```

## A gramática

Toda a tradução está em `Simple.g4`: as ações entre chaves imprimem o código de pilha enquanto o parser reconhece a entrada. O parser gerado pelo ANTLR já está versionado em `src/main/java/br/ufma/ecp/parser/`, e o `pom.xml` traz o ANTLR 4.9.2 como dependência.

<!-- CONFERIR: os arquivos gerados dizem ANTLR 4.9.3, e o pom usa 4.9.2. Funciona (testei), mas vale alinhar as versões. -->

Para gerar o parser de novo depois de mudar a gramática:

```bash
antlr4 -package br.ufma.ecp.parser -o src/main/java/br/ufma/ecp/parser Simple.g4
```

<!-- CONFERIR: comando de geração. O pom não tem o plugin do ANTLR; o comando acima é o usual da ferramenta antlr4, mas não sei como você gerou os arquivos (VS Code?). -->

## Como compilar e rodar

Requer Java e Maven. Rode a partir da raiz do repositório, porque o programa lê `input.si` da pasta atual.

```bash
mvn package -Dmaven.compiler.source=8 -Dmaven.compiler.target=8
mvn dependency:build-classpath -Dmdep.outputFile=cp.txt
java -cp target/classes:$(cat cp.txt) br.ufma.ecp.App
```

<!-- CONFERIR: o pom.xml pede Java 1.7, que os JDKs atuais não compilam mais; por isso as opções -D acima. Atualizar o pom (e talvez pôr o exec-maven-plugin) simplificaria para um só comando. -->

Veja também o [simplestradutor-java](https://github.com/lambdageo-edu/simplestradutor-java), o mesmo tradutor escrito à mão, com um interpretador para o código de pilha.

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE).
