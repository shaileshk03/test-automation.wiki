#   MySQL connector jar file (3 party API)
#   read data from database a class is there "Driver manager"
#   DriverManager.GetConnection() // function 
#   it will ask 3 parameter  
#   DriverManager.GetConncetion(URL.Username.Password)

 Ex:
   public class DataBaseConnection{

   public static void main(String []arg){

  //Step 1 Register that driver
   Class.forName("com.mysql.jdbc.driver");

  //Step 2 establish connection
   Connection conn = DriverManager.GetConncetion("URL","root","Password");

  // Create a statement for write query 
   Statement st = conn.createstatement();

   ResultSet r = st.executeQuery("Select * from employee");

   while(r.hasNext()){

   System.out.println(r.getInt(1) +":::" +r.getString(2) +"::::"+r.getString(3));

   { { { 

   ------------------------------------------------------
   EX:  Expected List 

   public class DataBaseConnection1{
   public static void main(String []arg){

  //Step 1
   Class.forName("com.mysql.jdbc.driver");

  //Step 2 
   Connection conn = DriverManager.GetConncetion("URL","root","Password");

  // Create a statment for write query 
   Statement st = conn.createstatement();

   ResultSet r = st.executeQuery("Select * from employee");

   List ExpectedList = new ArrayList();   

   while(r.Next()){

   ExpectedList.add(r.getInt(1) +":::" +r.getString(2) +"::::"+r.getString(3))
    }
   System.out.println(expectedList);
   }}