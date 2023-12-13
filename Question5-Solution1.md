
TR
* Soru 5'te bizden istenen görev girilen sayının faktöriyelini hesaplayan bir proje yapmak.<br>
* Birinci çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözümde ilk başta kullanıcıdan bir sayı girmesini isteriz. Sonra girilen sayıyı for döngüsü kullanarak hesaplarız ve ekrana yazdırırız.
* Faktöriyel fonksiyonu verilen pozitif tam sayının kendinden önceki bütün tam sayılarla 1'e inilinceye kadar çarpılması sonucunda elde edilen çarpımı gösterir. 7! = 7.6.5.4.3.2.1 = 5040 


EN 
* The task requested from us in Question 5 is to create a project that calculates the factorial of the entered number.<br>
* In the first solution, we will do it using the code block below. In this solution, we first ask the user to enter a number. Then we calculate the entered number using a for loop and print it on the screen.
* The factorial function shows the product obtained by multiplying the given positive integer with all the integers before it until it is reduced to 1.


```

Console.Write("Enter a number: ");
int number = Convert.ToInt32(Console.ReadLine());
int factorial = 1;
for (int i = 1; i <= number; i++)
{
   factorial *= i;
}
Console.WriteLine(number + "! = " + factorial);

Console.ReadLine();
```



![Screenshot_103](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/409e03ca-9936-4b42-a8d5-b282b1027859)



# Question5 Solution2
TR
* Soru 5'te bizden istenen görev girilen sayının faktöriyelini hesaplayan bir proje yapmak.<br>
* İkinci çözümde aşağıdaki kod bloğunu kullanarak yapacağız.  Bu çözümde kullanıcıdan bir sayı girmesini isteyeceğiz. Girilen sayıyı while döngüsü ile birlikte kullanarak sonucu ekrana yazdıracağız.


EN
* The task requested from us in Question 5 is to create a project that calculates the factorial of the entered number.<br>
* In the second solution, we will do it using the code block below. In this solution, we will ask the user to enter a number. We will print the result to the screen by using the entered number with the while loop.


```

Console.Write("Enter a number");
int number = Convert.ToInt32(Console.ReadLine());

int factorial = 1;

while (number > 1)
{
    factorial *= number;
    number--;
}

Console.WriteLine("factorial = " + factorial);
```



![Screenshot_104](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/769e700b-494c-453f-9ab9-bc886c5d6827)


## Question5 Solution3 
TR
* Soru 5'te bizden istenen görev girilen sayının faktöriyelini hesaplayan bir proje yapmak.<br>
* Üçüncü çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözümde kullanıcıdan bir sayı girmesini isteyeceğiz. Sonra do while döngüsü yardımıyla sonucu ekrana yazdıracağız. 

EN
* The task requested from us in Question 5 is to create a project that calculates the factorial of the entered number. <br>
* In the third solution we will do it using the code block below. In this solution, we will ask the user to enter a number. Then we will print the result to the screen with the help of the do while loop.


```
Console.Write("Enter a number");
int number = Convert.ToInt32(Console.ReadLine());

int factorial = 1;

do
{

    factorial *= number;
    number--;
    if (number == 0)
        break;
}while (true);
Console.WriteLine("factorial = " + factorial);

```



![Screenshot_105](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/62981e30-ad8d-49e3-bade-267cd260340a)




### Question5 Solution4 
TR
* Soru 5'te bizden istenen görev girilen sayının faktöriyelini hesaplayan bir proje yapmak.<br>
* Dördüncü çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözümde kullanıcı bir sayı girecek ve biz faktöriyel hesaplama kuralında olduğu gibi ekrana sayının değeri neyse o kadar çarptırp sonucu öyle yazdıracağız. Örnek 3! = 3.2.1 = 6 şeklinde olacak. 


EN
* The task requested from us in Question 5 is to create a project that calculates the factorial of the entered number.<br>
* In the fourth solution we will do it using the code block below. In this solution, the user will enter a number and, as in the factorial calculation rule, we will multiply the value of the number on the screen and print the result. Example 3! = 3.2.1 = 6


```
Console.WriteLine("Enter a number");
int number = Convert.ToInt32(Console.ReadLine());

int conclusion = 1;
string _conclusion = ""; 
while (number>0)
{
   conclusion *= number;
    if (number != 1)
        _conclusion += $"{number} x ";
    else
        _conclusion += $"{number} = {conclusion}" ;
    number--;
}
Console.WriteLine(_conclusion);
```


![Screenshot_106](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/1b6ff2f4-2725-41d5-8a5e-7add2b693c16)


#### Question5 Solution5 
TR
* Soru 5'te bizden istenen görev girilen sayının faktöriyelini hesaplayan bir proje yapmak.<br>
* Beşinci çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Bu kod, kullanıcının girdiği sayının faktöriyelini özyinelemeli bir fonksiyon kullanarak hesaplar ve sonucu ekrana yazdırır.

EN
* The task requested from us in Question 5 is to create a project that calculates the factorial of the entered number.<br>
* In the fifth solution we will do it using the code block below. This code calculates the factorial of the number entered by the user using a recursive function and prints the result to the screen.



```
Console.WriteLine("Please enter a number");
int number = int.Parse(Console.ReadLine());
Console.WriteLine(factorial(number));
static int factorial (int number)
{
    if (number > 1)
        return number * factorial(--number);
    return number;
}
```



![Screenshot_107](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/b4a66629-d6f8-49b4-9bc5-a55bde4286a4)






