# Lista de Exercícios de AEDS: Árvore Binária de Busca em Java

Resolução de uma lista de exercícios de Algoritmos e Estruturas de Dados (AEDS) sobre árvores binárias de busca (BST) com chaves inteiras.

## O que foi implementado

Todos os métodos ficam na classe `BST`:

| Exercício | Método | Abordagem |
|---|---|---|
| 1. Menor valor da árvore | `findMinIterative()` | Iterativa: desce até o nó mais à esquerda |
| 2. Percursos | `inorder()`, `preorder()`, `postorder()` | Recursiva |
| 3. Inserção e remoção | `insert(int)`, `delete(int)` | Recursiva. Na remoção de um nó com dois filhos, usa o sucessor em ordem |
| 4. Altura da árvore | `calculateHeightIterative()` | Iterativa, percorrendo nível a nível (BFS) com uma fila. Conta arestas: uma árvore só com a raiz tem altura 0 |
| 5. Caminhos da raiz até cada folha | `findPathsToLeaves()` | Recursiva com backtracking. Retorna `List<List<Integer>>` |
| 6. Nós em níveis ímpares | `countNodesAtOddLevels()` | BFS. A raiz fica no nível 1 |
| 7. Nós com chave par | `countEvenKeyNodes()` | Recursiva |

O `Main` executa o exercício 3: insere as chaves `7, 8, 4, 3, 2, 1, 6, 5`, mostra os três percursos, remove o `7` (a raiz) e o `6` e exibe a árvore final em ordem. Os outros métodos estão na classe `BST`, mas o `Main` não os chama.

## Tecnologias

- Java 22 (`pom.xml`)
- Maven
- IntelliJ IDEA

## Estrutura

```
src/main/java/org/example/
├── BST.java    # árvore e métodos dos exercícios
├── Node.java   # nó (chave e filhos esquerdo/direito)
└── Main.java   # demonstração do exercício 3
```

## Como executar

Na raiz do repositório:

```sh
javac -d out src/main/java/org/example/*.java
java -cp out org.example.Main
```

## Autor

Aquiles Ascar ([github.com/aquilesascar](https://github.com/aquilesascar))
