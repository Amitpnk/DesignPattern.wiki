Abstract Factory Pattern provides a way to encapsulate a group of individual factories that have a common theme.

In the scenario, where if there is two or more factory class with common theme (like private or public sector.
 

## Solutions

client

```cs
    #region Lazy loading

    ConsoleColorMethod("Lazy loading");
    Console.WriteLine("Enter your skill set for job opening (like JavaScript,c#,Net)");

    string knowledgeLazyLoading = "Javascript";

    Console.WriteLine(LazyLoadingFactory.Create(knowledgeLazyLoading.ToLower()));

    // When we call second time, it doesn't add to temp Dictionary in LazyLoadingFactory class file
    Console.WriteLine(LazyLoadingFactory.Create(knowledgeLazyLoading.ToLower()));

    #endregion

```

```cs

  public static class LazyLoadingFactory
    {
        private static Lazy<Dictionary<string, string>> skill = null;

        static LazyLoadingFactory()
        {
            skill = new Lazy<Dictionary<string, string>>(() => LoadCustomer());
        }

        private static Dictionary<string, string> LoadCustomer()
        {
            Dictionary<string, string> temp = new Dictionary<string, string>();

            temp.Add("javascript", "Requirement matches");
            temp.Add("c#", "Requirement matches");

            return temp;
        }

        public static string Create(string skillType)
        {
            // Design Pattern : RIP Pattern  
            return skill.Value[skillType];
        }
    }


```
