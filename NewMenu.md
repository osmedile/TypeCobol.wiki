**Introduction**
* [[The TypeCobol Initiative|Introduction]]
* [[License]]
* [[Roadmap]]
* [[FAQ]]
* [[Limitations of our Cobol parser|Limitations]]

**TypeCobol language in a nutshell**
  * [[Types|TypeCobolTypesNutshell]]
  * [[Type samples|TypesSample]]
  * [[Procedures & Functions|TypeCobolFunctionNutshell]]

**TypeCobol language**

* [[Types (typedef and type)|TypeCobolTypes]]
  * [[UNSAFE clause|TypeCobolUnsafe]]
  * Special types
    * [[Booleans|TypeCobolTypeBool]]
    * [[Date|TypeCobolTypeDate]]
  * [[Detailled specs|Cobol02TYPEDEF]]
  * [[Code generation|TypeCobolTypeCodegen]]

* [[:: operator|TypeCobolNameQualification]]
  * [[:: operator with Index|TypeCobolIndexQualification]]
  * [[Detailled specs|TypeCobolNameQualificationSyntax]]
  
* [[Procedures & Functions|TypeCobolFunctions]]
  * [[Detailled specs|TypeCobolFunctionsSyntax]]
  * [[Code generation|TypeCobolFunctionsCodegen]]

* [[Comment|TypeCobolComment]] 

* [[Namespaces|Namespaces]]

* [[Error|TypeCobolError]] 
  * [[Detailled specs |TypeCobolErrorSyntax]] 
  * [[Code generation|TypeCobolErrorCodeGen]] 

* Minor changes
  * [[Pointer|Pointer]] 

* [[Detailed Rules|DetailedRules]] 


**[[Code generation |TypeCobolCodegen]]**

**[[Command Line Interface|Command-Line-Interface]]**

**TypeCobol Editor**
* [[TypeCobol Editor|EditorIntro]]
* [[RDZ minimal integration|RDZPreprocessor]]

**(Type)Cobol parser API**
  * [[How to parse a (Type)Cobol program using our API|How-to-parse-a-program]]
  * [[How to read data from a program|How-to-read-data-from-a-program]]

**TypeCobol architecture**
  * [[Glossary|ArchitectureGlossary]]
  * [[Main phases|TypeCobolMainPhases]]
  * [[How to extend the grammar and semantic check (full example) | https://github.com/TypeCobolTeam/TypeCobol/issues/1176]]
  * [[File|TypeCobolFile]]
    * [[Find on disk|TypeCobolFileLocation]]
    * [[Encoding|TypeCobolFileEncoding]]
    * [[End of lines|TypeCobolFileLines]]
  * [[Text|TypeCobolText]]
  * Code analysis steps
    * [[Scanner|TypeCobolStepScanner]]
    * [[Preprocessor|TypeCobolStepPreprocessor]]
    * [[Code elements parser|TypeCobolStepParserCodeElements]]
  * [[Program class parser|TypeCobolStepParserProgramClass]]
  * [[Type checker|TypeCobolStepTypeChecker]]
  * [[Error handler|TypeCobolStepErrorHandler]]
  * [[Grammars Composition|GrammarComposition]]
  * [[Code generation|TechCodeGeneration]]
  * [[TypeCobol Incremental Pipeline|TypeCobolIncrementalPipeline]]

**(Type)Cobol concepts / reference doc**
* [[Cobol concepts|CobolConcepts]]
  * [[Program structure|CobolProgramStructure]]

**Contributing**
* [[How to contribute|DevHowTo]]
* [[Git branching model|BranchingModel]]
* [[Commit guidelines|CommitRules]]
* [[How to create a release|HowToRelease]]
