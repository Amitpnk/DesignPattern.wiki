Decouples an abstraction from its implementation so that the two can vary independently

* This pattern is used to separate an abstraction from its implementation so that both can be modified independently.
* This pattern involves an interface which acts as a bridge between the abstraction class and implementer classes.
* By decoupling an abstraction, With Bridge pattern both types of classes can be modified without affecting to each other.
 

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
    #region Bridge design pattern

    ConsoleColorMethod("Bridge design pattern");
    Payment order = new CardPayment();
    order.IPaymentSystem = new CitiPaymentSystem();
    order.MakePayment();

    order.IPaymentSystem = new ICICIPaymentSystem();
    order.MakePayment();

    order = new NetBankingPayment();
    order.IPaymentSystem = new CitiPaymentSystem();
    order.MakePayment();
    #endregion

```

```cs

    // Implementor interface
    public interface IPaymentSystem
    {
        void ProcessPayment(string paymentSystem);
    }

    //ConcreteImplementor 
    public class CitiPaymentSystem : IPaymentSystem
    {
        public void ProcessPayment(string paymentSystem)
        {
            Console.WriteLine("Using CitiBank gateway for  " + paymentSystem);
        }
    }

    public class ICICIPaymentSystem : IPaymentSystem
    {
        public void ProcessPayment(string paymentSystem)
        {
            Console.WriteLine("Using IDBIBank gateway for  " + paymentSystem);
        }
    }

    // Abstraction
    public abstract class Payment
    {
        public IPaymentSystem IPaymentSystem;
        public abstract void MakePayment();
    }

    //RefinedAbstraction
    public class CardPayment : Payment
    {
        public override void MakePayment()
        {
            IPaymentSystem.ProcessPayment("Card Payment");
        }
    }

    public class NetBankingPayment : Payment
    {
        public override void MakePayment()
        {
            IPaymentSystem.ProcessPayment("NetBanking Payment");
        }
    }


```
