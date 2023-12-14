
TR
* Soru 8 de bizden istenilen görev girilen pozitif sayının kaç basamaklı olduğunu söyleyen projeyi yapmak.<br>
* Birinci çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı pozitif sayı girişi yapacak. for döngüsü yardımıyla sayının kaç basamaklı olduğunu hesaplayacağız ve sonunda ekrana kaç basamaklı olduğunu yazdıracağız.


EN
* The task requested from us in Question 8 is to make a project that tells how many digits the entered positive number has.<br>
* In the first solution, we will do it using the code block below. The user will enter a positive number. With the help of the for loop, we will calculate how many digits the number has and finally print how many digits it has on the screen.


```
User

Console.WriteLine("Please enter the number you want to know the number of digits.");
 Double number = Double.Parse(Console.ReadLine());

int counter = 0;

for(; number >= 10;)
{
	number/= 10;
	counter++;
}
counter++; 
 

Console.WriteLine($"{number} place value of number {counter}"); 

```



![Screenshot_117](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/c8e05b68-122c-46dd-a55c-532488f884e1)

