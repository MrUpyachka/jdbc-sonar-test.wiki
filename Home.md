Welcome to the jdbc-sonar-test wiki!

Here is Qulice log:
{code}
`[INFO] `
`[INFO] --- spring-boot-maven-plugin:2.0.5.RELEASE:repackage (default) @ jdbc-sonar-test ---`
`[INFO] `
`[INFO] --- qulice-maven-plugin:0.18.14:check (default) @ jdbc-sonar-test ---`
`Feb 02, 2019 9:34:07 PM net.sourceforge.pmd.lang.ast.xpath.Attribute getValue`
`WARNING: Use of deprecated attribute 'FieldDeclaration/@VariableName' in XPath query`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[11]: Empty line or comment between imports is not allowed (ImportCohesionCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[0]: Cant find method comment (MultilineJavadocTagsCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[0]: Problem finding class/interface comment (JavadocTagsCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[1]: Line does not match expected header line of '/*'. (HeaderCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[1]: Missing package-info.java file. (JavadocPackageCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[12]: Extra separation in import group before 'javax.annotation.PostConstruct' (ImportOrderCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[12]: Wrong order for 'javax.annotation.PostConstruct' import. (ImportOrderCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[14]: Wrong order for 'java.sql.PreparedStatement' import. (ImportOrderCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[21]: Missing a Javadoc comment. (JavadocTypeCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[24]: Missing a Javadoc comment. (JavadocTypeCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[25]: Missing a Javadoc comment. (JavadocMethodCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[28]: Fields and methods should be before inner classes. (InnerTypeLastCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[28]: Missing a Javadoc comment. (JavadocVariableCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[29]: 'VARIABLE_DEF' should be separated from previous statement. (EmptyLineSeparatorCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[29]: Fields and methods should be before inner classes. (InnerTypeLastCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[29]: Missing a Javadoc comment. (JavadocVariableCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[30]: 'VARIABLE_DEF' should be separated from previous statement. (EmptyLineSeparatorCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[30]: Fields and methods should be before inner classes. (InnerTypeLastCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[30]: Missing a Javadoc comment. (JavadocVariableCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[31]: 'VARIABLE_DEF' should be separated from previous statement. (EmptyLineSeparatorCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[31]: Fields and methods should be before inner classes. (InnerTypeLastCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[31]: Missing a Javadoc comment. (JavadocVariableCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[33]: Fields and methods should be before inner classes. (InnerTypeLastCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[33]: Missing a Javadoc comment. (JavadocVariableCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[34]: Name 'dataSource' must match pattern '^(id|[a-z]{3,12})$'. (MemberNameCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[36]: This method must be static, because it does not refer to "this" (NonStaticMethodCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[36]: Class 'Application' looks like designed for extension (can be subclassed), but the method 'executeChecks' does not have javadoc that explains how to do that safely. If class is not designed for extension consider making the class 'Application' final or making the method 'executeChecks' static/final/abstract/empty, or adding allowed annotation for the method. (DesignForExtensionCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[36]: Fields and methods should be before inner classes. (InnerTypeLastCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[36]: Missing a Javadoc comment. (JavadocMethodCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[38]: Comments in method body are prohibited (MethodBodyCommentsCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[39]: Line is longer than 100 characters (found 128). (LineLengthCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[39]: Method call to 'executeStatementFrom' needs "this.". (RequireThisCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[39]: Reference to instance variable 'dataSource' needs "this.". (RequireThisCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[39]: Concatenation of string literals prohibited (StringLiteralsConcatenationCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[40]: Comments in method body are prohibited (MethodBodyCommentsCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[42]: Method call to 'executeStatementFrom' needs "this.". (RequireThisCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[42]: Reference to instance variable 'dataSource' needs "this.". (RequireThisCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[43]: Parameter tableName should be final. (FinalParametersCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[43]: Name 'tableName' must match pattern '^(id|[a-z]{3,12})$'. (LocalVariableNameCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[44]: Comments in method body are prohibited (MethodBodyCommentsCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[45]: Line is longer than 100 characters (found 132). (LineLengthCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[45]: Method call to 'executeStatementFrom' needs "this.". (RequireThisCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[45]: Reference to instance variable 'dataSource' needs "this.". (RequireThisCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[45]: Concatenation of string literals prohibited (StringLiteralsConcatenationCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[46]: Comments in method body are prohibited (MethodBodyCommentsCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[47]: Line is longer than 100 characters (found 143). (LineLengthCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[47]: Method call to 'executeStatementFrom' needs "this.". (RequireThisCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[47]: Reference to instance variable 'dataSource' needs "this.". (RequireThisCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[51]: This method must be static, because it does not refer to "this" (NonStaticMethodCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[51]: Fields and methods should be before inner classes. (InnerTypeLastCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[51]: Missing a Javadoc comment. (JavadocMethodCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[51]: Parameter statementFactory should be final. (FinalParametersCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[51]: Name 'statementFactory' must match pattern '^(id|[a-z]{3,})$'. (ParameterNameCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[52]: Reference to instance variable 'dataSource' needs "this.". (RequireThisCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[54]: '10001' is a magic number. (MagicNumberCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[57]: Name 'metaData' must match pattern '^(id|[a-z]{3,12})$'. (LocalVariableNameCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[57]: Variable 'metaData' should be declared final. (FinalLocalVariableCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[58]: Variable 'columns' should be declared final. (FinalLocalVariableCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[60]: Usage of type 'HashMap' is not allowed. (IllegalTypeCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[60]: Variable 'map' should be declared final. (FinalLocalVariableCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[61]: Name 'i' must match pattern '^(id|[a-z]{3,12})$'. (LocalVariableNameCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[71]: Wrong method declaration order (MethodsOrderCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[71]: Fields and methods should be before inner classes. (InnerTypeLastCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[71]: Missing a Javadoc comment. (JavadocMethodCheck)`
`[INFO] Checkstyle: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[71]: Parameter args should be final. (FinalParametersCheck)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[72-72]: Unnecessary use of fully qualified name 'local.tests.upya.jdbc.Application' due to existing same package import 'local.tests.upya.jdbc.*' (UnnecessaryFullyQualifiedName)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[31-31]: Static fields should be accessed in a static way [CLASS_NAME.FIELD_NAME]. (StaticAccessToStaticFields)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[31-31]: Static fields should be accessed in a static way [CLASS_NAME.FIELD_NAME]. (StaticAccessToStaticFields)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[39-39]: Static fields should be accessed in a static way [CLASS_NAME.FIELD_NAME]. (StaticAccessToStaticFields)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[41-41]: Static fields should be accessed in a static way [CLASS_NAME.FIELD_NAME]. (StaticAccessToStaticFields)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[43-43]: Static fields should be accessed in a static way [CLASS_NAME.FIELD_NAME]. (StaticAccessToStaticFields)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[71-73]: Public static methods are prohibited. (ProhibitPublicStaticMethods)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[28-28]: Fields should be declared at the top of the class, before any method declarations, constructors, initializers or inner classes. (FieldDeclarationsShouldBeAtStartOfClass)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[29-29]: Fields should be declared at the top of the class, before any method declarations, constructors, initializers or inner classes. (FieldDeclarationsShouldBeAtStartOfClass)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[30-30]: Fields should be declared at the top of the class, before any method declarations, constructors, initializers or inner classes. (FieldDeclarationsShouldBeAtStartOfClass)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[31-31]: Fields should be declared at the top of the class, before any method declarations, constructors, initializers or inner classes. (FieldDeclarationsShouldBeAtStartOfClass)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[34-34]: Fields should be declared at the top of the class, before any method declarations, constructors, initializers or inner classes. (FieldDeclarationsShouldBeAtStartOfClass)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[43-43]: Local variable 'tableName' could be declared final (LocalVariableCouldBeFinal)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[57-57]: Local variable 'metaData' could be declared final (LocalVariableCouldBeFinal)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[58-58]: Local variable 'columns' could be declared final (LocalVariableCouldBeFinal)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[60-60]: Local variable 'map' could be declared final (LocalVariableCouldBeFinal)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[51-51]: Parameter 'statementFactory' is not assigned and could be declared final (MethodArgumentCouldBeFinal)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[71-71]: Parameter 'args' is not assigned and could be declared final (MethodArgumentCouldBeFinal)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[54-54]: Number 10001 should separate every third digit with an underscore (UseUnderscoresInNumericLiterals)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[39-39]: The String literal "select * from " appears 2 times in this file; the first occurrence is on line 39 (AvoidDuplicateLiterals)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[39-39]: The String literal " where id = ?" appears 2 times in this file; the first occurrence is on line 39 (AvoidDuplicateLiterals)`
`[INFO] PMD: .\jdbc-sonar-test\src\main\java\local\tests\upya\jdbc\Application.java[41-41]: The String literal "select * from %s where id = ?" appears 2 times in this file; the first occurrence is on line 41 (AvoidDuplicateLiterals)`
`[INFO] Read our quality policy: http://www.qulice.com/quality.html`
`[INFO] ------------------------------------------------------------------------`
`[INFO] BUILD FAILURE`
`[INFO] ------------------------------------------------------------------------`
`[INFO] Total time: 5.313 s`
`[INFO] Finished at: 2019-02-02T21:34:08+01:00`
`[INFO] Final Memory: 40M/471M`
`[INFO] -------------------------------{code}-----------------------------------------`
`[ERROR] Failed to execute goal com.qulice:qulice-maven-plugin:0.18.14:check (default) on project jdbc-sonar-test: Failure: There are 87 violations -> [Help 1]`

