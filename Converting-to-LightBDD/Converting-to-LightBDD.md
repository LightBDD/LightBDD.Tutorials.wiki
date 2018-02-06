## Content

This tutorial shows how to convert regular unit tests to LightBDD scenarios.  
It covers basics how to install and enable LightBDD, write steps and share state between them as well as execution progress and reporting.  
It bases on xunit test framework, but it is applicable to any framework LightBDD integrates with.  

## Converting unit tests to LightBDD

In this tutorial I would like to present how to convert regular tests into LightBDD scenarios.

For this purpose I have created a sample [CustomerManagement](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement) project for managing customers.  
It exposes interface that allows to create customers and retrieve them by ID: 
```c#
public interface ICustomerService
{
    Guid CreateCustomer(CustomerCreateRequest request);
    Customer GetById(Guid customerId);
}
```
(source: [CustomerManagement/ICustomerService.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement/ICustomerService.cs#L5))


It also provides sample implementation: [CustomerService](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement/CustomerService.cs).

The [CustomerManagement.Tests](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests) project contains tests for this class, written with [xunit test framework](https://xunit.github.io/) and it looks as follows: 
```c#
public class CustomerServiceTests
{
    [Fact]
    public void CreatingCustomer()
    {
        //arrange
        var service = new CustomerService();
        var createRequest = new CustomerCreateRequest
        {
            FirstName = "Bob",
            LastName = "Johnson",
            Address = "High St. 1, AB1 2CD, London"
        };

        //act
        var customerId = service.CreateCustomer(createRequest);

        //assert
        Assert.NotEqual(Guid.Empty, customerId);
    }

    [Fact]
    public void RetrievingCustomer()
    {
        //arrange
        var service = new CustomerService();
        var createRequest = new CustomerCreateRequest
        {
            FirstName = "Bob",
            LastName = "Johnson",
            Address = "High St. 1, AB1 2CD, London"
        };
        var customerId = service.CreateCustomer(createRequest);

        //act
        var retrievedCustomer = service.GetById(customerId);

        //assert
        Assert.NotNull(retrievedCustomer);
        Assert.Equal(customerId, retrievedCustomer.Id);
        Assert.Equal(createRequest.FirstName, retrievedCustomer.FirstName);
        Assert.Equal(createRequest.LastName, retrievedCustomer.LastName);
        Assert.Equal(createRequest.Address, retrievedCustomer.Address);
    }

    [Fact]
    public void RetrievingNonExistentCustomer()
    {
        //arrange
        var service = new CustomerService();
        var customerId = Guid.NewGuid();

        //act
        var retrievedCustomer = service.GetById(customerId);

        //assert
        Assert.Null(retrievedCustomer);
    }
}
```
(source: [CustomerManagement.Tests/CustomerServiceTests.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/CustomerServiceTests.cs#L6))



### 1. Extract test steps

Let's take a closer look at first test here: 
```c#
[Fact]
public void CreatingCustomer()
{
    //arrange
    var service = new CustomerService();
    var createRequest = new CustomerCreateRequest
    {
        FirstName = "Bob",
        LastName = "Johnson",
        Address = "High St. 1, AB1 2CD, London"
    };

    //act
    var customerId = service.CreateCustomer(createRequest);

    //assert
    Assert.NotEqual(Guid.Empty, customerId);
}
```
(source: [CustomerManagement.Tests/CustomerServiceTests.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/CustomerServiceTests.cs#L8))


The test is composed from *arrange*, *act* and *assert* blocks of code. Let's try to extract them to separate *Given*/*When*/*Then* methods and give them descriptive names.

The first step will look like this: 
```c#
private void Given_the_customer_service()
{
    _service = new CustomerService();
}
```
(source: [CustomerManagement.Tests/RefactoredCustomerServiceTests.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/RefactoredCustomerServiceTests.cs#L56))


It's name indicates now that we will be given a customer service that we can use later in scenario.
The service instance is shared now with other steps via class field.

*Note: Using test class fields in *xunit* and *mstest* is perfectly fine, however you have to remember that *nunit* shares test class instance between tests, so it is worth to clear their values explicitly in `SetUp` or `TearDown` methods*

Finally, to make it easier to read, I used the snake case for the method name.

Next, I'll extract step indicating that we are dealing with new customer: 
```c#
private void Given_a_new_customer()
{
    _createRequest = new CustomerCreateRequest
    {
        FirstName = "Bob",
        LastName = "Johnson",
        Address = "High St. 1, AB1 2CD, London"
    };
}
```
(source: [CustomerManagement.Tests/RefactoredCustomerServiceTests.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/RefactoredCustomerServiceTests.cs#L61))



Similarly to previous step, this one is also a *Given* step and uses field to store our request instance.

Now it is the time to extract the *When* step: 
```c#
private void When_I_create_that_customer_in_the_customer_service()
{
    _customerId = _service.CreateCustomer(_createRequest);
}
```
(source: [CustomerManagement.Tests/RefactoredCustomerServiceTests.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/RefactoredCustomerServiceTests.cs#L82))


...and store the method result.

The last step will look like this: 
```c#
private void Then_customer_service_should_return_customer_ID()
{
    Assert.NotEqual(Guid.Empty, _customerId);
}
```
(source: [CustomerManagement.Tests/RefactoredCustomerServiceTests.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/RefactoredCustomerServiceTests.cs#L92))


As this step contains assertions, it starts with *Then* prefix where name describes what *should* happen.

After refactoring, our test method looks now as follows: 
```c#
[Fact]
public void CreatingCustomer()
{
    //arrange
    Given_the_customer_service();
    Given_a_new_customer();

    //act
    When_I_create_that_customer_in_the_customer_service();

    //assert
    Then_customer_service_should_return_customer_ID();
}
```
(source: [CustomerManagement.Tests/RefactoredCustomerServiceTests.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/RefactoredCustomerServiceTests.cs#L13))



We can now re-run the tests and see that it still works like before, however the test itself is written in behavioral style.

If we follow the same approach to refactor other tests, we will end up with code looking more or less like this: 
```c#
public class RefactoredCustomerServiceTests
{
    private ICustomerService _service;
    private CustomerCreateRequest _createRequest;
    private Guid _customerId;
    private Customer _retrievedCustomer;

    [Fact]
    public void CreatingCustomer()
    {
        //arrange
        Given_the_customer_service();
        Given_a_new_customer();

        //act
        When_I_create_that_customer_in_the_customer_service();

        //assert
        Then_customer_service_should_return_customer_ID();
    }

    [Fact]
    public void RetrievingCustomer()
    {
        //arrange
        Given_the_customer_service();
        Given_an_existing_customer_with_known_ID();

        //act
        When_I_request_customer_by_that_customer_ID();

        //assert
        Then_customer_service_should_return_customer();
        Then_the_returned_customer_should_have_expected_details();
    }

    [Fact]
    public void RetrievingNonExistentCustomer()
    {
        //arrange
        Given_the_customer_service();
        Given_an_customer_ID_of_nonexistent_customer();

        //act
        When_I_request_customer_by_that_customer_ID();

        //assert
        Then_customer_service_should_return_null_customer();
    }

    private void Given_the_customer_service()
    {
        _service = new CustomerService();
    }

    private void Given_a_new_customer()
    {
        _createRequest = new CustomerCreateRequest
        {
            FirstName = "Bob",
            LastName = "Johnson",
            Address = "High St. 1, AB1 2CD, London"
        };
    }

    private void Given_an_customer_ID_of_nonexistent_customer()
    {
        _customerId = Guid.NewGuid();
    }

    private void Given_an_existing_customer_with_known_ID()
    {
        Given_a_new_customer();
        When_I_create_that_customer_in_the_customer_service();
    }

    private void When_I_create_that_customer_in_the_customer_service()
    {
        _customerId = _service.CreateCustomer(_createRequest);
    }

    private void When_I_request_customer_by_that_customer_ID()
    {
        _retrievedCustomer = _service.GetById(_customerId);
    }

    private void Then_customer_service_should_return_customer_ID()
    {
        Assert.NotEqual(Guid.Empty, _customerId);
    }

    private void Then_customer_service_should_return_customer()
    {
        Assert.NotNull(_retrievedCustomer);
    }

    private void Then_customer_service_should_return_null_customer()
    {
        Assert.Null(_retrievedCustomer);
    }

    private void Then_the_returned_customer_should_have_expected_details()
    {
        Assert.Equal(_customerId, _retrievedCustomer.Id);
        Assert.Equal(_createRequest.FirstName, _retrievedCustomer.FirstName);
        Assert.Equal(_createRequest.LastName, _retrievedCustomer.LastName);
        Assert.Equal(_createRequest.Address, _retrievedCustomer.Address);
    }
}
```
(source: [CustomerManagement.Tests/RefactoredCustomerServiceTests.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/RefactoredCustomerServiceTests.cs#L6))



### 2. Install LightBDD

Now, it is time to install LightBDD. As tests are written with *xunit*, I will install **LightBDD.XUnit2** package. In new csproj format, it is a matter of adding following line: 
```xml
<PackageReference Include="LightBDD.XUnit2" Version="2.3.3" />
```
(source: [CustomerManagement.Tests/CustomerManagement.Tests.csproj](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/CustomerManagement.Tests.csproj#L8))


In old csprojs, it will be easier to use *Nuget Package Manager* UI to install **LightBDD.XUnit2**.

### 3. Convert tests to Scenarios

As tests are refactored now to the behavioral style, converting them to scenarios is simple and consists of following steps:
1. Making test class inheriting `FeatureFixture` base class,
2. Changing `[Fact]` or `[Theory]` attributes to `[Scenario]` attribute,
3. Wrapping all steps in one of `Runner.RunScenario*` method. For simplicity, I'll use basic scenario syntax, i.e. `Runner.RunScenario()` from `LightBDD.Framework.Scenarios.Basic` namespace.

Let's take a look on the sample test before and after conversion...

Before it looked like this: 
```c#
[Fact]
public void CreatingCustomer()
{
    //arrange
    var service = new CustomerService();
    var createRequest = new CustomerCreateRequest
    {
        FirstName = "Bob",
        LastName = "Johnson",
        Address = "High St. 1, AB1 2CD, London"
    };

    //act
    var customerId = service.CreateCustomer(createRequest);

    //assert
    Assert.NotEqual(Guid.Empty, customerId);
}
```
(source: [CustomerManagement.Tests/CustomerServiceTests.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/CustomerServiceTests.cs#L8))


After change, it looks like this: 
```c#
[Scenario]
public void Creating_new_customer()
{
    Runner.RunScenario(

        Given_the_customer_service,
        Given_a_new_customer,
        When_I_create_that_customer_in_the_customer_service,
        Then_customer_service_should_return_customer_ID);
}
```
(source: [CustomerManagement.Tests/Customer_management_feature.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/Customer_management_feature.cs#L10))



The whole test class looks like this: 
```c#
public partial class Customer_management_feature : FeatureFixture
{
    [Scenario]
    public void Creating_new_customer()
    {
        Runner.RunScenario(

            Given_the_customer_service,
            Given_a_new_customer,
            When_I_create_that_customer_in_the_customer_service,
            Then_customer_service_should_return_customer_ID);
    }

    [Scenario]
    public void Retrieving_existing_customer()
    {
        Runner.RunScenario(

            Given_the_customer_service,
            Given_an_existing_customer_with_known_ID,
            When_I_request_customer_by_that_customer_ID,
            Then_customer_service_should_return_customer,
            Then_the_returned_customer_should_have_expected_details);
    }

    [Scenario]
    public void Retrieving_non_existent_customer()
    {
        Runner.RunScenario(

            Given_the_customer_service,
            Given_a_customer_ID_of_nonexistent_customer,
            When_I_request_customer_by_that_customer_ID,
            Then_customer_service_should_return_null_customer);
    }
}
```
(source: [CustomerManagement.Tests/Customer_management_feature.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/Customer_management_feature.cs#L8))



In fact I have made a few more alterations here:
* I renamed class and scenarios to use snake case and changed the name to describe better the feature that we are testing here,
* I moved all the step methods and fields to a [Customer_management_feature.Steps.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/Customer_management_feature.Steps.cs) file in order to make scenarios easy to read.

### 4. Run tests

Before running the tests, we have to do one more small thing - add LightBDD scope (that is necessary to enable LightBDD integration): 
```c#
[assembly: LightBddScope]
```
(source: [CustomerManagement.Tests/Customer_management_feature.cs](https://github.com/LightBDD/LightBDD.Tutorials/blob/master/tutorials/CustomerManagement.Tests/Customer_management_feature.cs#L4))


If you forget to add it and try running tests, they will fail with a message like this:  
`LightBddScopeAttribute is not defined in the project. Please ensure that following attribute, or attribute extending it is defined at assembly level: [assembly:LightBddScopeAttribute]`.

Now we are ready to run the tests in exactly same way as before - we can use Visual Studio Test Explorer, Resharper or `dotnet xunit` command.

After test run we can notice few additional differences:

First of all, we will see all the steps printed in the test Output window or on console, including the step status and execution time.

When tests are run with `dotnet xunit` command, we can observe steps execution progress in real time - the sample output of this command looks like this:
```
Detecting target frameworks in CustomerManagement.Tests.csproj...
Locating binaries for framework net46...
Running desktop CLR tests for framework net46...
  Discovering: CustomerManagement.Tests
  Discovered:  CustomerManagement.Tests
  Starting:    CustomerManagement.Tests
Fi=000,Fa=000,Pe=000 #   > FEATURE: Customer management feature
Fi=000,Fa=000,Pe=001 #  1> SCENARIO: Retrieving existing customer
Fi=000,Fa=000,Pe=001 #  1>   STEP 1/5: GIVEN the customer service...
Fi=000,Fa=000,Pe=001 #  1>   STEP 1/5: GIVEN the customer service (Passed after 14ms)
Fi=000,Fa=000,Pe=001 #  1>   STEP 2/5: AND an existing customer with known ID...
Fi=000,Fa=000,Pe=001 #  1>   STEP 2/5: AND an existing customer with known ID (Passed after <1ms)
Fi=000,Fa=000,Pe=001 #  1>   STEP 3/5: WHEN I request customer by that customer ID...
Fi=000,Fa=000,Pe=001 #  1>   STEP 3/5: WHEN I request customer by that customer ID (Passed after <1ms)
Fi=000,Fa=000,Pe=001 #  1>   STEP 4/5: THEN customer service should return customer...
Fi=000,Fa=000,Pe=001 #  1>   STEP 4/5: THEN customer service should return customer (Passed after <1ms)
Fi=000,Fa=000,Pe=001 #  1>   STEP 5/5: AND the returned customer should have expected details...
Fi=000,Fa=000,Pe=001 #  1>   STEP 5/5: AND the returned customer should have expected details (Passed after <1ms)
Fi=001,Fa=000,Pe=000 #  1>   SCENARIO RESULT: Passed after 59ms
Fi=001,Fa=000,Pe=001 #  2> SCENARIO: Creating new customer
Fi=001,Fa=000,Pe=001 #  2>   STEP 1/4: GIVEN the customer service...
Fi=001,Fa=000,Pe=001 #  2>   STEP 1/4: GIVEN the customer service (Passed after <1ms)
Fi=001,Fa=000,Pe=001 #  2>   STEP 2/4: AND a new customer...
Fi=001,Fa=000,Pe=001 #  2>   STEP 2/4: AND a new customer (Passed after <1ms)
Fi=001,Fa=000,Pe=001 #  2>   STEP 3/4: WHEN I create that customer in the customer service...
Fi=001,Fa=000,Pe=001 #  2>   STEP 3/4: WHEN I create that customer in the customer service (Passed after <1ms)
Fi=001,Fa=000,Pe=001 #  2>   STEP 4/4: THEN customer service should return customer ID...
Fi=001,Fa=000,Pe=001 #  2>   STEP 4/4: THEN customer service should return customer ID (Passed after <1ms)
Fi=002,Fa=000,Pe=000 #  2>   SCENARIO RESULT: Passed after <1ms
Fi=002,Fa=000,Pe=001 #  3> SCENARIO: Retrieving non existent customer
Fi=002,Fa=000,Pe=001 #  3>   STEP 1/4: GIVEN the customer service...
Fi=002,Fa=000,Pe=001 #  3>   STEP 1/4: GIVEN the customer service (Passed after <1ms)
Fi=002,Fa=000,Pe=001 #  3>   STEP 2/4: AND a customer ID of nonexistent customer...
Fi=002,Fa=000,Pe=001 #  3>   STEP 2/4: AND a customer ID of nonexistent customer (Passed after <1ms)
Fi=002,Fa=000,Pe=001 #  3>   STEP 3/4: WHEN I request customer by that customer ID...
Fi=002,Fa=000,Pe=001 #  3>   STEP 3/4: WHEN I request customer by that customer ID (Passed after <1ms)
Fi=002,Fa=000,Pe=001 #  3>   STEP 4/4: THEN customer service should return null customer...
Fi=002,Fa=000,Pe=001 #  3>   STEP 4/4: THEN customer service should return null customer (Passed after <1ms)
Fi=003,Fa=000,Pe=000 #  3>   SCENARIO RESULT: Passed after <1ms
Fi=003,Fa=000,Pe=000 #   > FEATURE FINISHED: Customer management feature
  Finished:    CustomerManagement.Tests
=== TEST EXECUTION SUMMARY ===
   CustomerManagement.Tests  Total: 9, Errors: 0, Failed: 0, Skipped: 0, Time: 0,285s

```
*Note: This tutorial bases on xunit, however other integrations also offers such functionality - see [LightBDD Test Framework Integrations](https://github.com/LightBDD/LightBDD/wiki/Test-Framework-Integrations) wiki page for more details.*

Other difference is that report files are created in directory where tests were executed (for this tutorial it will be in `CustomerManagement.Tests\bin\Debug\net46\Reports` directory).  
The sample `FeaturesReport.html` looks like this: [FeaturesReport.html](http://htmlpreview.github.io/?https://raw.githubusercontent.com/wiki/LightBDD/LightBDD.Tutorials/Converting-to-LightBDD/FeaturesReport.html)

### Summary

As LightBDD integrates on top of the test frameworks, converting standard tests to LightBDD scenarios is rather a simple process - it is a matter of refactoring the tests to *given-when-then* step methods and wrapping them with LightBDD runner call.

As soon as the tests are converted, their execution progress can be tracked on the console and they will be included in the html report file.