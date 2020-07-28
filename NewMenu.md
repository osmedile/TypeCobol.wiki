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

Domaine sémantique
- Beaucoup de tests dupliqués du Checker. De plus la logique de créer les éléments dans les Builder et de les contrôler dans les Checker n'est plus respecter
- Beaucoup de tests dupliqués
- Du code dupliqué pour la résolution des symboles
- suppression du code mort et de code dupliqué divers
- Création de tests pour les Symboles
- Mise en avant de bugs/code jamais fait sur la résolution des Function
- Corrections des locks

CFG
- Suppression dépendance cyclique entre le coeur du parseur et le CFG (ex: class ParagraphSymbol)
- Suppression du code en double pour la résolution des paragraphes + correction d'un bug sur la résolution des paragraphes #1710, #351, #1737
- Mécanique générique pour brancher le CFG/DFA et de futurs analyses sur le parseur. VS mécanique précédente où l'appelant devait mettre en place un Listener et gérer également le débranchement de ce Listener. On exposait la mécanique interne à l'appelant et nous empêchait toute évolution technique
- Séparation du modèle objet produit par le CFG de la façon de le générer. Auparant on exposait le "CFGBuilder" à l'appelant et il fallait passer par ce builder pour naviguer dans le modèle (aller dans les pgms nested). Maintenant on n'expose plus que le modèle.
- Ajout de tests divers ( performs qui sortent via un go to, ordre incorret dans un perform thru)
- Découvertes de bugs
- Ajout de generics, remplacement d'object par Node
- use more explicit names for generic type arguments
- use stricter visibility when possible to avoid unproper usages
- découpage d'une grosse classe en plus petite parties
- remise à niveau du CFG pour Cobol V6.2
- suppression de code mort