
TR
* Soru 4 te bizden istenilen görev doğum tarihi girilen kişinin yaşını hesaplayan projeyi yapmak.<br>
* Birinci çözümünde aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözümde kullanıcı ilk olarak doğum tarihini girecek ve sonra hesaplanıp ekrana yazdırılıcak.


EN
* The task requested from us in Question 4 is to make a project that calculates the age of the person whose date of birth is entered.<br>
* In the first solution, we will do it using the code block below. In this solution, the user will first enter the date of birth and then it will be calculated and printed on the screen.

```
Console.WriteLine("Please enter your date of birth.");
DateTime dateofbirth = DateTime.Parse(Console.ReadLine());

int day = (DateTime.Now - dateofbirth).Days;

int age = day / 365;
int remainder = day / 365;
Console.WriteLine($"age : {age}| {age + 1} Number of days remaining to your age :{365 +(age*1/4) - remainder}");
```


![Screenshot_100](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/0e5c53d6-9636-4781-b5ef-e5b6f8541352)
