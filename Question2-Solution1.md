
TR
* İkinci soruda bizden istenilen görev kullanıcının girdiği iki sayının karelerinin toplamını bulmak.<br>
* Birinci çözüm olarak aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözüm kullanıcı önce birinci sonra ikinci sayıyı girecek sonra girilen sayıların kareleri toplamı ekrana yazdıracağız.<br>
* Bir sayının kareleri toplamını bulmak için sayıyı kendisiyle çarparız. Örn 6*6 = 36


EN
* In the second question, the task requested from us is to find the sum of the squares of the two numbers entered by the user.<br>
* As the second solution, we will do it using the code block below. In this solution, the user will first enter the first and then the second number, and then the sum of the squares of the entered numbers will be printed on the screen.<br>
* To find the sum of squares of a number, we multiply the number by itself.



``` Console.WriteLine("Please enter the first number.");
int number1 = Convert.ToInt32(Console.ReadLine());
number1 = number1 * number1;

Console.WriteLine("Please enter the second number.");
int number2 = Convert.ToInt32(Console.ReadLine());
number2 = number2 * number2;
```




![Screenshot_94](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/7968946a-d58f-4e24-b33b-caa4789ee02b)


# Question2 Solution2

TR
* İkinci soruda bizden istenilen görev kullanıcının girdiği iki sayının karelerinin toplamını bulmak.<br>
* İkinci çözüm olarak aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı bu çözümde de önce birinci sonra ikinci sayıyı girecek sonra Math.pow metodunu kullanarak sayıların kareleri toplamını bulup ekrana yazdıracağız.

EN
* In the second question, the task requested from us is to find the sum of the squares of the two numbers entered by the user.<br>
* As the second solution, we will do it using the code block below. In this solution, the user will first enter the first and then the second number, then we will use the Math.pow method to find the sum of the squares of the numbers and print them on the screen.
```
Console.WriteLine("Please enter the first number.");
int number1 = Convert.ToInt32(Console.ReadLine());

Console.WriteLine("Please enter the second number.");
int number2  = Convert.ToInt32(Console.ReadLine());

//Math.Pow(2,3): 2'nin 3. kuvvetini almak anlamına gelir.

double conclusion = Math.Pow(number1, 2) + Math.Pow(number2, 2);
Console.WriteLine(conclusion);
```



![Screenshot_95](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/a8246468-ce0f-4f81-8eee-73ce786365b6)


## Question2 Solution3
TR
* İkinci soruda bizden istenilen görev kullanıcının girdiği iki sayının karelerinin toplamını bulmak.<br>
* Üçüncü çözüm olarak aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı bu çözümde iki sayı girecek ve sayıların karelerini toplayıp ekrana yazdıracağız. Bu çözümde double türünü kullanarak ondalıklı sayılarında karesini öğrenebileceğiz.



EN
* In the second question, the task requested from us is to find the sum of the squares of the two numbers entered by the user.<br>
* As the third solution, we will do it using the code block below. In this solution, the user will enter two numbers and we will add the squares of the numbers and print them on the screen. In this solution, we will be able to learn the square of decimal numbers by using the double type.

```
Console.WriteLine("Please enter the first and second numbers.");
double conclusion = Math.Pow (int.Parse(Console.ReadLine()),2) + Math.Pow (int.Parse(Console.ReadLine()),2);
Console.WriteLine(conclusion);
```


![Screenshot_96](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/342ae8b0-0d8f-4f41-bffe-f980bc3e545a)





### Question2 Solution4
TR
* İkinci soruda bizden istenilen görev kullanıcının girdiği iki sayının karelerinin toplamını bulmak.<br>
* Dördüncü çözümünde aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı iki sayı girer. Önce birinci sonra ikinci sayının kareleri bulunur. En sonunda math.pow ile kareleri toplamını buluruz ve ekrana yazdırırız.


EN
* In the second question, the task requested from us is to find the sum of the squares of the two numbers entered by the user.<br>
* In the fourth solution, we will do it using the code block below. The user enters two numbers. First the squares of the first and then the second number are found. Finally, we find the sum of squares with math.pow and print it on the screen.

```
Console.WriteLine("Please enter the first and second numbers.");
Console.WriteLine(Math.Pow(int.Parse(Console.ReadLine()), 2) + Math.Pow(int.Parse(Console.ReadLine()), 2));
```


![Screenshot_97](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/dc03adb7-1bbe-4eb3-a4f7-8c4d4ce2d848)










