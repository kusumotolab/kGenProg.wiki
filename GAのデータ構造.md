混乱しがちなGAデータ構造の全体像．

※適当なメモ，誰か整理して

### Base
    ○ = {sourceCode: "a.java", line: 19, operation: delete, ...}
### Gene
    □ = [○, ○, ○, ...]
### Variant
    △ = {gene: □, generatedAST: ☆, fitness: 0.6, ...}
### AST
    ☆ = ...