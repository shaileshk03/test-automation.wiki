package Runner_ForFailedTestExecution;

import java.util.ArrayList;
import java.util.List;

import org.testng.TestNG;

public class testRunner {
	
	public static void main(String [] args){
		// Created object of TestNG class
		TestNG runner = new TestNG();
	 
		// Created List of string and list.add you can add multiple class 
		 List<String> list = new ArrayList<String>();
		
		// Copy failed.xml file path specified here 
		 list.add("F:/Selenium workspace/MyNewProject/WebDriver/test-output/testng-failed.xml");
		
		// runner Method pass the list so that it can execute given list of xml file test cases 
	    runner.setTestSuites(list);    
	    runner.run();
     }	
   }