### 1.	Student System
Your task is to create a database for the StudentSystem, using the EF Core Code First approach. It should look like this:
 
 ![StudentSystemDiagram](https://user-images.githubusercontent.com/106489962/222900674-30d41882-3f79-44b3-869d-0a7707fdfccf.png)
 
Constraints</br>
Your namespaces should be:</br>
-	P01_StudentSystem – for your Startup class, if you have one</br>
-	P01_StudentSystem.Data – for your DbContext</br>
-	P01_StudentSystem.Data.Models – for your models</br>
Your models should be:</br>
-	StudentSystemContext – your DbContext</br>

o	Student</br>
-	StudentId</br>
-	Name – up to 100 characters, unicode</br>
-	PhoneNumber – exactly 10 characters, not unicode, not required</br>
-	RegisteredOn</br>
-	Birthday – not required</br>

o	Course</br>
-	CourseId</br>
-	Name – up to 80 characters, unicode</br>
-	Description – unicode, not required</br>
-	StartDate</br>
-	EndDate</br>
-	Price</br>

o	Resource</br>
-	ResourceId</br>
-	Name – up to 50 characters, unicode</br>
-	Url – not unicode</br>
-	ResourceType – enum, can be Video, Presentation, Document or Other</br>
-	CourseId</br>

o	Homework</br>
-	HomeworkId</br>
-	Content – string, linking to a file, not unicode</br>
-	ContentType - enum, can be Application, Pdf or Zip</br>
-	SubmissionTime</br>
-	StudentId</br>
-	CourseId</br>

o	StudentCourse – mapping between Students and Courses</br>

Table relations:	</br>
-	One student can have many Courses </br>
-	One student can have many Homeworks </br>
-	One course can have many Students</br>
-	One course can have many Resources</br>
-	One course can have many Homeworks</br>
You will need a constructor, accepting DbContextOptions to test your solution in Judge!</br>