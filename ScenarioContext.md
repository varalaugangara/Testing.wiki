ScenarioContext is a static class that has a shared state during the execution of a scenario. It can be freely used as a dictionary by either storing an object of a specific type with or without specifying a string key. The ScenarioContext can be accessed by all the binding classes involved, so they can share the state.

ScenarioContext provides many different features to use, which we will also cover in detail in the following chapters. In this post we will go through the usage of ScenarioContext.Current. Using the below statements data can be passed with in the different steps of the SpecFlow test.

Set a value
ScenarioContext.Current[“key“] = value;

Get a value
var value = ScenarioContext.Current[“key“]

 

The only challenge in this is ScenarioContext returns an Object, it means that before using the value, it has to cast in the type in which it is meant to used. Look at the examples below:

int Type

ScenarioContext.Current[“key“] = value;

var value = (int)ScenarioContext.Current[“key“]

 

string Type

ScenarioContext.Current[“key“] = value;

var value = (string)ScenarioContext.Current[“key“]

 

Class object Type

ScenarioContext.Current[“key“] = object;

var value = (objectType)ScenarioContext.Current[“objectName“]

 

The implementation of the same test using this approach is the following.
Step Definition File


using System;
using TechTalk.SpecFlow;

namespace SpecFlowDemo.Steps
{
    [Binding]
    public sealed class ScenarioContextExample
    {
        [Given("I have entered (.*) into the calculator")]
        public void GivenIHaveEnteredSomethingIntoTheCalculator(int number)
        {
            ScenarioContext.Current["FirstNumber"] = number;
        }

        [Given(@"I also have entered (.*) into the calculator")]
        public void GivenIAlsoHaveEnteredIntoTheCalculator(int number)
        {
            ScenarioContext.Current["SecondNumber"] = number;
        }

        [When("I press add")]
        public void WhenIPressAdd()
        {
            var firstNumber = (int)ScenarioContext.Current["FirstNumber"];
            var secondNumber = (int)ScenarioContext.Current["SecondNumber"];
            ScenarioContext.Current["Result"] = firstNumber + secondNumber;
        }

        [Then("the result should be (.*) on the screen")]
        public void ThenTheResultShouldBe(int total)
        {
            var result = ScenarioContext.Current["Result"];
            if (!result.Equals(total))
            {
                throw new Exception("Total is not correct");
            }
            Console.Out.WriteLine("Test Passed");
        }
    }
}
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
using System;
using TechTalk.SpecFlow;
 
namespace SpecFlowDemo.Steps
{
    [Binding]
    public sealed class ScenarioContextExample
    {
        [Given("I have entered (.*) into the calculator")]
        public void GivenIHaveEnteredSomethingIntoTheCalculator(int number)
        {
            ScenarioContext.Current["FirstNumber"] = number;
        }
 
        [Given(@"I also have entered (.*) into the calculator")]
        public void GivenIAlsoHaveEnteredIntoTheCalculator(int number)
        {
            ScenarioContext.Current["SecondNumber"] = number;
        }
 
        [When("I press add")]
        public void WhenIPressAdd()
        {
            var firstNumber = (int)ScenarioContext.Current["FirstNumber"];
            var secondNumber = (int)ScenarioContext.Current["SecondNumber"];
            ScenarioContext.Current["Result"] = firstNumber + secondNumber;
        }
 
        [Then("the result should be (.*) on the screen")]
        public void ThenTheResultShouldBe(int total)
        {
            var result = ScenarioContext.Current["Result"];
            if (!result.Equals(total))
            {
                throw new Exception("Total is not correct");
            }
            Console.Out.WriteLine("Test Passed");
        }
    }
}
 

 

 

ScenarioContext Current in SpecFlow
This is much nicer version of using ScenarioContext Current in SpecFlow. Does the same trick but more readable and suggested.

 

Set a value
ScenarioContext.Current.Add(string key, object value);

Get a value
var value = ScenarioContext.Current.Get<Type>(string Key);

 

The implementation of the same test using this approach is the following.
Step Definition File


using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using TechTalk.SpecFlow;

namespace SpecFlowDemo.Steps
{
    [Binding]
    public sealed class ScenarioContextExample
    {
        [Given("I have entered (.*) into the calculator")]
        public void GivenIHaveEnteredSomethingIntoTheCalculator(int number)
        {
            ScenarioContext.Current.Add("FirstNumber", number);
        }

        [Given(@"I also have entered (.*) into the calculator")]
        public void GivenIAlsoHaveEnteredIntoTheCalculator(int number)
        {
            ScenarioContext.Current.Add("SecondNumber", number);
        }

        [When("I press add")]
        public void WhenIPressAdd()
        {
            var firstNumber = ScenarioContext.Current.Get<int>("FirstNumber");
            var secondNumber = ScenarioContext.Current.Get<int>("SecondNumber");
            ScenarioContext.Current.Add("Result", firstNumber + secondNumber);
        }

        [Then("the result should be (.*) on the screen")]
        public void ThenTheResultShouldBe(int result)
        {
            var actualResult = ScenarioContext.Current.Get<int>("Result");
            if (!actualResult.Equals(result))
            {
                throw new Exception("Total is not correct");
            }
            Console.Out.WriteLine("Test Passed");
        }
    }
}
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using TechTalk.SpecFlow;
 
namespace SpecFlowDemo.Steps
{
    [Binding]
    public sealed class ScenarioContextExample
    {
        [Given("I have entered (.*) into the calculator")]
        public void GivenIHaveEnteredSomethingIntoTheCalculator(int number)
        {
            ScenarioContext.Current.Add("FirstNumber", number);
        }
 
        [Given(@"I also have entered (.*) into the calculator")]
        public void GivenIAlsoHaveEnteredIntoTheCalculator(int number)
        {
            ScenarioContext.Current.Add("SecondNumber", number);
        }
 
        [When("I press add")]
        public void WhenIPressAdd()
        {
            var firstNumber = ScenarioContext.Current.Get<int>("FirstNumber");
            var secondNumber = ScenarioContext.Current.Get<int>("SecondNumber");
            ScenarioContext.Current.Add("Result", firstNumber + secondNumber);
        }
 
        [Then("the result should be (.*) on the screen")]
        public void ThenTheResultShouldBe(int result)
        {
            var actualResult = ScenarioContext.Current.Get<int>("Result");
            if (!actualResult.Equals(result))
            {
                throw new Exception("Total is not correct");
            }
            Console.Out.WriteLine("Test Passed");
        }
    }
}
Note: This is not so difficult, but keep in mind, that the Context will be emptied for the next Scenario. You can pass data just between steps in the same Scenario.

 

This approach can start to get a little ugly, we also have to make sure our dictionary keys are correct in all the steps where we set or retrieve data. By default, it’s also weakly-typed – the dictionary just stores objects so we can end up with casts every time we retrieve data.

Notably, a call to Get() when the type doesn’t exist e.g. Get<BogusType>() will result in the following exception being thrown:

System.Collections.Generic.KeyNotFoundException.