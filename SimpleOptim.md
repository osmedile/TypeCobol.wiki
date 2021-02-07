CrossChecker
```C#
public static void CheckParagraph(Paragraph paragraph)
        {
            var paragraphs = paragraph.SymbolTable.GetParagraphs(paragraph.Name);

            if(paragraphs != null)
            {
                var filter = paragraphs.Where(p => p.SemanticData.Owner == paragraph.SemanticData.Owner);

                //Paragraphs can't have the same name within the same section
                if (filter.Any())
                {
                    //Get the name of the scope to display in diagnostic message
                    var scope = string.IsNullOrEmpty(paragraph.Parent.Name) ? paragraph.Parent.ID : paragraph.Parent.Name;
                    DiagnosticUtils.AddError(paragraph, $"Paragraph \'{paragraph.Name}\' already declared in {scope}", MessageCode.Warning);
                }
            }

            CheckIsNotEmpty("Paragraph", paragraph);
        }
```



SymbolTable
```C#
        /// <summary>
        /// Get all paragraphs in the current scope.
        /// </summary>
        /// <returns>The collection of paragraph names</returns>
        public List<Paragraph> GetParagraphs(string paragraphName)
        {
            if(Paragraphs.TryGetValue(paragraphName, out List<Paragraph> paragraphs)) {
                return paragraphs;
            }
            return null;
        }
```