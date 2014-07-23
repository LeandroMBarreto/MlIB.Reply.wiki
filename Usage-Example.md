```
namespace ConsoleApplication1
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine(" = Sum Calculator =");
            Console.WriteLine("Enter first number:");
            var n1 = Console.ReadLine();
            Console.WriteLine("Enter next number:");
            var n2 = Console.ReadLine();
            var result = Sum(n1, n2);

            if (result.HasError) 
                Console.WriteLine(result.ErrorMessage);
            else Console.WriteLine("Result: " + result.Value);

            Console.ReadKey();
        }

        static mError<int> Sum(string s1, string s2)
        {
            int n1, n2;

            if (Int32.TryParse(s1, out n1) == false)
                return mError.With("Error: First number is invalid!", 0);

            if (Int32.TryParse(s2, out n2) == false)
                return mError.With("Error: Second number is invalid!", 0);

            return mError.None(n1 + n2);
        }

    }
}
```

Try it: 
https://www.nuget.org/packages/mErrorWrapper/