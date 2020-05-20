Provide a unified interface to a set of interfaces in a subsystem

* Knows which subsystem classes are responsible for a request.
* And it delegates client requests to appropriate subsystem objects
 

### UML Diagram script from

```uml
[<frame>Abstract factory design pattern|
  [client] o- [<abstract>InvestmentFactory|  GetProduct(string productType)]
  [InvestmentFactory] <:-- [PrivateSectorFactory|  GetProduct(string productType) ]
  [InvestmentFactory] <:-- [PublicSectorFactory |  GetProduct(string productType) ]
  [<interface>IInvestment] <- [SBI]
  [<interface>IInvestment] <- [ICICI]
  [<interface>IInvestment] <- [GovtFund]
  [<interface>IInvestment] <- [RelianceFund]
  [PublicSectorFactory]-->[SBI]
  [PublicSectorFactory]-->[GovtFund]
  [PublicSectorFactory]-->[ICICI]
  [PublicSectorFactory]-->[RelianceFund]
]
```

## Solutions

client

```cs
    #region Facade design pattern
    ConsoleColorMethod("Facade design pattern");

    AadharFacade aadharFacade = new AadharFacade();
    aadharFacade.CreateAadhar();
    #endregion

```

```cs

    interface IAadhar
    {
        void Capture();
        void Validate();
    }

    class BiometricInfo : IAadhar
    {
        public void Capture()
        {
            Console.WriteLine("Biometric Info is captured.");
        }

        public void Validate()
        {
            Console.WriteLine("Biometric Info is verified.");
        }
    }

    class DemographicInfo : IAadhar
    {
        public void Capture()
        {
            Console.WriteLine("Demographic Info is captured.");
        }

        public void Validate()
        {
            Console.WriteLine("Demographic Info is verified.");
        }
    }

    public class AadharFacade
    {
        DemographicInfo demographicInfo;
        BiometricInfo biometricInfo;

        public AadharFacade()
        {
            demographicInfo = new DemographicInfo();
            biometricInfo = new BiometricInfo();
        }

        public void CreateAadhar()
        {
            Console.WriteLine("*****Creating Aadhar*****");

            Thread.Sleep(2000);
            demographicInfo.Capture();

            Thread.Sleep(2000);
            demographicInfo.Validate();

            Thread.Sleep(2000);
            biometricInfo.Capture();

            Thread.Sleep(2000);
            biometricInfo.Validate();

            Thread.Sleep(2000);
            Console.WriteLine("*****Aadhar Creation Done*****");
        }
    }


```
