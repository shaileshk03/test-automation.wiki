package Selenium_BasicScripts;

import java.util.Iterator;
import java.util.Set;
import java.util.concurrent.TimeUnit;
import org.openqa.selenium.By;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.firefox.FirefoxDriver;
import org.testng.annotations.Test;

public class windowSwitchDemo {
	
	WebDriver driver;

	@Test
	public void switchChildWindow() throws InterruptedException
	  {		
   driver = new FirefoxDriver();	
  
 driver.manage().window().maximize();

  driver.get("https://accounts.google.com/SignUp?service=mail&continue=https://mail.google.com/mail/?pc=topnav-about-en");

  driver.manage().timeouts().implicitlyWait(30, TimeUnit.SECONDS);

  String parent_window=driver.getWindowHandle();

  System.out.println("Before Switching title is "+ driver.getTitle());

  driver.findElement(By.xpath("//*[@id='wrapper']/div[2]/div/div[1]/p/a")).click();

  Set<String> s1 = driver.getWindowHandles();

  Iterator<String> i1 =s1.iterator();
		
  while(i1.hasNext()){

  String chid_window=i1.next();			

  if(!parent_window.equalsIgnoreCase(chid_window)){	

  driver.switchTo().window(chid_window);

  Thread.sleep(10000);

  System.out.println("After Switching" +driver.getTitle());

  driver.close();
  }
  }
 driver.switchTo().window(parent_window);    

 System.out.println("Back to parent window"+driver.getTitle());
 }
}
