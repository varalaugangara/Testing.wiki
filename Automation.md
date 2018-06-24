What Is Build Verification Testing, Bvt?

Answer :

Build Verification Testing is a group of tests that execute on every newly build of products for verification in which the build is testable prior to the release of build into the hands of the test team. The main stream functionality of the application software is tested using BVT. BVT lets the developers know if any serious problems exist with the build. They save the test team time and frustration by avoiding the test of an unstable build.

Question 8. What Are The Steps Involved In The Automation Process ?

Answer :

In the automation process, steps involved are

Selecting the Test tool
Define scope of automation
Planning, design and development
Test execution
Maintenance


driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);

Implicit wait:

When an implicit wait is implemented in tests, if WebDriver cannot find an element in the Document Object Model (DOM), it will wait for a defined amount of time for the element to appear in the DOM. In other terms, an implicit wait polls the DOM for a certain amount of time when trying to find an element or elements if they are not immediately available.

Implicit waits can slow down your tests because once set, the implicit wait is set for the life of the WebDriver object’s instance. This means that when an application responds normally, it will still wait for each element to appear in the DOM which increases the overall execution time.

Another downside is if for example you set the waiting limit to be 5 seconds and the elements appears in the DOM in 6 seconds, your tests will fail because you told it to wait a maximum of 5 seconds.

An example of an implicit wait is:

driver.manage().timeouts().implicitlyWait(10, TimeUnit.SECONDS);

Explicit wait:

Explicit waits are better than implicit wait. Unlike an implicit wait, you can write custom code or conditions for a wait before proceeding further in the code.

An explicit wait can be used where synchronization is needed, for example, the page is loaded but we are still waiting for a call to complete and an element to appear.

Selenium WebDriver provides WebDriverWait and ExpectedCondition classes for implementing an explicit wait. The ExpectedCondition class provides a set of predefined conditions to wait before proceeding further in the code.

An example of an explicit wait is:

WebDriverWait wait = new WebDriverWait(driver, 10);

wait.until(ExpectedConditions.titleContains("selenium"));
To summarize:

Implicit wait time is applied to all elements in your script and Explicit wait time is applied only for a particular specified element.



How would you count the number of elements on a page?
This is a common selenium interview question because in many cases you want to click on an item from a list. So it is important to know how to count the elements and select the correct one from the list.

We first need to locate the node element where the items are listed. For example, in the HTML code below:

<ul id="movies">
    <li>movie title 1</li>
    <li>movie title 2</li>
    .
    .
    .
    <li>movie title 50</li>
</ul>
The root element can be located using

List<WebElement> movies = driver.findElements(By.cssSelector(ul#movies li))
Then we can use the .size() to get the number of <li> elements

int numberOfMovies = movies.size();


How can you check if a checkbox or a radio button is selected?
We can use the .isSelected() method, e.g.

driver.FindElement(By.id("id_of_checkbox")).isSelected();


Is there a way to do drag and drop in Selenium WebDriver?
Yes, we can use the following code to do drag and drop

Actions action = new Actions(driver);
        WebElement start = driver.findElement(By.cssSelector(“div.source”));
        WebElement end = driver.findElement(By.cssSelector(“div.target”));
        action.dragAndDrop(start,end).perform();

How would you check if an element is visible on the page?
We can use isDisplayed() method. The return type of the method is boolean. So if it returns true then the element is visible otherwise it is not.

driver.findElement(By.id(“id_of_element”)).isDisplayed();

How to check if a button is enabled page?
We can Use isEnabled() method. The return type of the method is boolean. So if it returns true then the button is enabled else not enabled.

driver.findElement(By.id(“id_of_element”)).isEnabled();