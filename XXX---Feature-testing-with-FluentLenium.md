We're going to use FluentLenium to write Feature tests for a Spring Boot application.

Create a simple Spring Boot web application with:

    $ spring init hello -d=web
    $ cd hello

Add the following to your pom.xml under the <dependencies> element:

	<dependency>
	    <groupId>org.fluentlenium</groupId>
	    <artifactId>fluentlenium-core</artifactId>
	    <version>0.10.3</version>
	    <scope>test</scope>
	</dependency>

Create a features folder/package under src/test/java.

Then create src/test/java/features/HomepageTest.javawith the following contents:

	package features;

	import demo.DemoApplication;
	import org.fluentlenium.adapter.FluentTest;
	import org.junit.Test;
	import org.junit.runner.RunWith;
	import org.springframework.boot.test.IntegrationTest;
	import org.springframework.boot.test.SpringApplicationConfiguration;
	import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;
	import org.springframework.test.context.web.WebAppConfiguration;

	import static org.hamcrest.CoreMatchers.equalTo;
	import static org.hamcrest.CoreMatchers.is;
	import static org.hamcrest.MatcherAssert.assertThat;

	@RunWith(SpringJUnit4ClassRunner.class)
	@SpringApplicationConfiguration(classes = DemoApplication.class)
	@WebAppConfiguration
	@IntegrationTest
	public class HomepageTest extends FluentTest {
	    @Test
	    public void homepage_showsBlogPosts() {
	        goTo("http://localhost:8080/");
	        assertThat(title(), is(equalTo("Hello, world!")));
	    }
	}

Now run your test with mvn test and watch test fail. Yay!

Create src/main/resources/static/index.htmlwith the following:

	<html>
	    <head>
	        <title>Hello, world!</title>
	    </head>

	    <body>
	        <h1>Hello, world!</h1>
	    </body>
	</html>

Now run your test with mvn test and watch it pass!
