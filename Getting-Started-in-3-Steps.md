This is a quick 10 minutes tutorial to Gauge. We will write tests to see if the Google Knowledge Graph returns the correct answer for the query "US president".
# Contents
[0. Prerequisites](#prerequisites)  
[1. Installation](#installation)  
[2. Creating a Project](#projectCreation)  
[3. Converting to Knowledge Graph testing project](#projectEnhancement)  


# <a name="prerequisites"></a>0. Prerequisites
We will be using Java for this tutorial. Please make sure you have the following tools/softwares installed on your system.

1. [JDK 6+](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
2. [Maven](https://maven.apache.org/download.cgi)
3. [IntelliJ Idea](https://www.jetbrains.com/idea/download/)

**Note:** Gauge also supports C# and Ruby apart from Java.

# <a name="installation"></a>1. Installation

**1.1 Installing Gauge**

To install Gauge, just go to [Gauge downloads page](http://getgauge.io/download.html), download the relevant installer and install.

The installer should also add `gauge` command to your system's `PATH` variable. 

To verify, go to Terminal (or Command Prompt if you are on Windows) and type the below command 
```
gauge -v
```
It should print out the current version of gauge:
```
Gauge version: 0.1.5

Plugins
-------
No plugins found
Plugins can be installed with `gauge --install {plugin-name}`
```

If it shows an error message like `command not found`, try adding gauge to your `PATH`.

**1.2 Installing Language Plugin**

Install the Gauge Java plugin using the following command.
```
gauge --install java
```

**1.3 Installing IDE Plugin**

You need to install [Gauge](https://plugins.jetbrains.com/plugin/7535?pr=) plugin in IntelliJ. For step-by-step instructions, [click here](http://getgauge.io/documentation/user/current/ide_support/intellij_idea.html).

# <a name="projectCreation"></a>2. Creating a Project

**2.1 Creating Gauge project using Maven in IntelliJ**

Let's create a 'Hello World' Gauge project.

* Go to File > New Project
* Choose `Maven` as the project type from the left-hand side panel.
* Select 'Create from archetype`.
* Select the gauge archetype: `com.thoughtworks.gauge.maven:gauge-maven-plugin`.
* If the archetype is not available, you can `Add Archetype` by entering the following details
 * GroupId: `com.thoughtworks.gauge.maven`
 * ArtifactId: `gauge-maven-plugin`
 * Version: `1.0.2` or the [latest version number](https://github.com/getgauge/gauge-maven-plugin/releases)
![Adding Gauge Maven Archetype](http://getgauge.io/documentation/user/current/ide_support/intellij-screenshots/creation/maven_add_archetype.png)
* Once the correct archetype is selected, click Next. Enter GroupId and ArtifactId for the new Maven project and click Next.
 * GroupId: `com.thoughtworks.gauge.maven`
 * ArtifactId: `GaugeSampleProject`
 * Version: `1.0-SNAPSHOT`
* Verify the Maven settings and click Next.
* Enter project name of your choice and click Finish. (It may take some time for Maven to create the project.)

**2.2 Running Gauge Specifications**

Running Gauge specifications is very easy. In the project view on IntelliJ, right click on the `specs` folder and click `Run 'Specifications'`. This will run all the specifications in the project.

OPTIONAL: If you want to run specifications from terminal, navigate to the project folder and run the following command.
```
gauge specs
```

**2.3 Diving into specifications**

* Open `hello_world.spec` file in the specs folder.

# <a name="projectEnhancement"></a>3. Converting to Knowledge Graph testing project

Just a reminder, we want to test if Google Knowledge Graph returns the correct answer for the query "US President".

We will do this using Selenium web driver.

* Let's start by adding selenium web driver as a dependency. Go to `pom.xml` and the following lines in the `dependencies` section. Wait for some time for IntelliJ to resolve the dependencies.
```
<dependency>
	<groupId>org.seleniumhq.selenium</groupId>
	<artifactId>selenium-java</artifactId>
	<version>2.47.1</version>
</dependency>
```
* Create a new specification called `knowledge_graph.spec` in the `specs` folder. Add the following lines to it.
```
Google Knowledege Graph Specification
=====================================

Google knowledge graph should return the name of US President
-------------------------------------------------------------

* Navigate to "https://www.google.co.in"
* Enter query "US President" in the search box and submit
* The knowledge graph box should show "Barack Obama" as result
```
* Create a new Java class called `GoogleTest` in `src/main/test/java` folder. Add the following code to it.
```
import com.thoughtworks.gauge.AfterScenario;
import com.thoughtworks.gauge.BeforeScenario;
import com.thoughtworks.gauge.Step;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.chrome.ChromeDriver;

import static org.junit.Assert.assertEquals;

public class GoogleTest {

    private WebDriver driver;

    @BeforeScenario
    public void setup() {
        //System.setProperty("webdriver.chrome.driver", "/path/to/chromedriver");
        driver = new ChromeDriver();
    }

    @Step("Navigate to <https://www.google.co.in>")
    public void navigateTo(String url) throws InterruptedException {
        driver.get(url);
        Thread.sleep(2000);
    }

    @Step("Enter query <US President> in the search box and submit")
    public void enterQuery(String query) throws InterruptedException {
        WebElement searchBox = driver.findElement(By.name("q"));
        searchBox.sendKeys(query);
        searchBox.submit();
        Thread.sleep(2000);
    }

    @Step("The knowledge graph box should show <Barack Obama> as result")
    public void verifySearchResult(String resultString) {
        WebElement result = driver.findElement(By.className("_eF"));
        assertEquals(resultString, result.getText());
    }

    @AfterScenario
    public void tearDown() {
        driver.close();
        driver.quit();
    }
}
```
* Right click on the `specs` folder and click `Run 'specifications'`.
  * If the chrome driver is not on your system `PATH`, uncomment line 17 specify the path to your chrome driver.`System.setProperty("webdriver.chrome.driver", "/path/to/chromedriver");`
  * If the specifications still fail, increase the timeout in steps to 5000 or more.`Thread.sleep(5000);`