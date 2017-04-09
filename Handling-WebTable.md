
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.TimeUnit;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.WebElement;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.testng.annotations.AfterTest;
import org.testng.annotations.BeforeTest;
import org.testng.annotations.Test;

public class DynamicWebTable {

	WebDriver driver;
	String BaseUrl;
	
	@BeforeTest
	public void setUp()
	 {
	 driver = new FirefoxDriver();
	 BaseUrl="http://www.moneycontrol.com/";	
	 }
	@Test(enabled=true)
	public void Handling_Dynamic_WebTable() throws InterruptedException
	{
	driver.get(BaseUrl);
	driver.manage().window().maximize();
	driver.manage().timeouts().implicitlyWait(20, TimeUnit.SECONDS);
	// Get table 
	 WebElement table = driver.findElement(By.xpath("html/body/section/div/div[2]/aside/div[3]/div[2]/div[3]")); 
   
	 // Now get all the TR elements from the table 
	   List<WebElement> allRows = table.findElements(By.tagName("tr")); 
	   for(int i=0; i<allRows.size();i++){
	   String rows =allRows.get(i).getText();
	   System.out.println(rows);
	   }
	  }
	@AfterTest
	public void tearDown()
	{
	 driver.quit(); 	
	}
      }
