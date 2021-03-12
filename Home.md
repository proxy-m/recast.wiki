Welcome to the recast wiki!

Example of usage:

```
const ast = recast.parse(source);
const b = recast.types.builders;
ast.program.body.unshift(
  b.variableDeclaration("const", [
    b.variableDeclarator(
      b.identifier("moduleName"),
      b.callExpression(
        b.identifier("require"),
        [b.literal("moduleName")]
      )
    )
  ])
);
console.log(recast.print(ast).code);
```