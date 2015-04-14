ASTParser.newParser(AST.JLS4);\\
parser.setKind(OPTION);\\
parser.setSource(File);\\
parser.createAST(null) return a CompilationUnit.\\


### File:
* Need convert File in an char[].

### OPTIONS:
*  **static int** K_CLASS_BODY_DECLARATIONS: Kind constant used to request that the source be parsed as a sequence of class body declarations.
*  **static int** K_COMPILATION_UNIT: Kind constant used to request that the source be parsed as a compilation unit.
*  **static int** K_EXPRESSION: Kind constant used to request that the source be parsed as a single expression.
*  **static int** K_STATEMENTS: Kind constant used to request that the source be parsed as a sequence of statements.

### AST.JLS4
 This API is capable of handling all constructs in the Java language as described in Java SE 7 Edition (JLS7) as specified by JSR336. JLS4 is a superset of all earlier versions of the Java language, and the JLS4 API can be used to manipulate programs written in all versions of the Java language up to and including Java SE 7 (aka JDK 1.7). 

