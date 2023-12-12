
TR
* Soru 3 te bizden istenilen görev 1'den 10'a kadar olan sayıların küplerinin toplamını bulan projeyi yapmak.<br>
* Birinci çözüm olarak aşağıdaki kod bloğunu kullanarak yapacağız. Bu projede amaç 1 den 10 a kadar olan sayıların küplerinin toplamını bulmak. Bu çözümde for döngüsünü kullanarak sayıların küpleri toplamını bulup ekrana yazdıracağız.

EN
* The task requested from us in Question 3 is to make a project that finds the sum of the cubes of the numbers from 1 to 10.<br>
* As the first solution, we will do it using the code block below. The aim of this project is to find the sum of the cubes of the numbers from 1 to 10. In this solution, we will use the for loop to find the sum of the cubes of the numbers and print them on the screen.


```
double totalresult = 0;
for (int i = 1; i <=10; i++)
{
    totalresult += Math.Pow(i, 3);
}
Console.WriteLine(totalresult);
```



![Screenshot_98](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/135f723a-39e0-432b-8234-f9feec3284b0)

# Question3 Solution2
TR
* Soru 3 te bizden istenilen görev 1'den 10'a kadar olan sayıların küplerinin toplamını bulan projeyi yapmak.<br>
* İkinci çözüm olarak aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözümde while döngüsünü kullanarak küpleri toplamını bulacağız ve en sonunda da ekrana yazdıracağız.

EN
* The task requested from us in Question 3 is to make a project that finds the sum of the cubes of the numbers from 1 to 10.<br>
* As the second solution, we will do it using the code block below. In this solution, we will find the sum of the cubes using the while loop and finally print it on the screen.


```
double totalresult = 0;
int i = 1;
while (i<=10)
{
    totalresult += Math.Pow(i, 3);
    i++;
}
Console.WriteLine(totalresult);
```

![Screenshot_98](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/f127510c-7e6f-4c5a-9ff9-ed7fcffc710e)



## Question3 Solution3
TR
* Soru 3 te bizden istenilen görev 1'den 10'a kadar olan sayıların küplerinin toplamını bulan projeyi yapmak.<br>
* Üçüncü çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözüm de ise do while döngüüsnü kullanarak sayıların küpleri toplamını bulup ekrana yazdıracağız.


EN
* The task requested from us in Question 3 is to make a project that finds the sum of the cubes of the numbers from 1 to 10.<br>
* In the third solution we will do it using the code block below. In this solution, we will use the do while loop to find the sum of the cubes of the numbers and print them on the screen.


```
int i = 1;
double totalresult = 0;

do
{

    totalresult += Math.Pow(i, 3);
    i++;

} while (i<=10);
Console.WriteLine(totalresult);
```

![Screenshot_98](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/f127510c-7e6f-4c5a-9ff9-ed7fcffc710e)




### Question3 Solution4
TR
* Soru 3 te bizden istenilen görev 1'den 10'a kadar olan sayıların küplerinin toplamını bulan projeyi yapmak.<br>
* Dördüncü çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözümde Ternary Operatorünü kullanarak yapacağız. While döngüsünüde kullanarak. 

EN
* The task requested from us in Question 3 is to make a project that finds the sum of the cubes of the numbers from 1 to 10.<br>
* In the fourth solution we will do it using the code block below. In this solution, we will do it using the Ternary Operator. By using while loop.

```        
int i = 1;
double conclusion = 0;

while (i <= 10)
{
    conclusion += Math.Pow(i, 3);
    Console.Write(i == 10 ? $"{i}³ = {conclusion}" : $"{i}³ + ");
    i++;
}
```
![Screenshot_99](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/e2e82bbb-c6b9-4814-a620-922c6bcb3f40)


#### Question3 Solution5
TR
* Soru 3 te bizden istenilen görev 1'den 10'a kadar olan sayıların küplerinin toplamını bulan projeyi yapmak.<br>
* Beşinci çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözümde küp alma işlemini sayıyı kendisiyle 3 kez çarparak elde edeceğiz ve ekrana çıktı olarak vereceğiz.


EN
* The task requested from us in Question 3 is to make a project that finds the sum of the cubes of the numbers from 1 to 10.<br>
* In the fifth solution we will do it using the code block below. In this solution, we will obtain the cube by multiplying the number by itself 3 times and output it to the screen.


```

int total = 0;
for (int i = 1; i <= 10; i++)
{

    int a = i * i * i;
    total += a;
}
Console.WriteLine(total);

```

![Screenshot_98](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/f127510c-7e6f-4c5a-9ff9-ed7fcffc710e)



##### Question3 Solution6
TR
* Soru 3 te bizden istenilen görev 1'den 10'a kadar olan sayıların küplerinin toplamını bulan projeyi yapmak.<br>
* Altıncı çözümde aşağıdaki kod bloğunu kullanarak yapacağız.Bu kod, 1'den 10'a kadar olan sayıları toplar, toplamın karesini alır ve sonucu ekrana yazdırır. Bu tip bir hesaplama genellikle matematikteki Gauss'un toplam formülü ile ilgili bir örneği temsil eder. ((n * (n + 1)) / 2)^2 formülü, 1'den n'e kadar olan sayıların toplamının karesini ifade eder.


EN
* The task requested from us in Question 3 is to make a project that finds the sum of the cubes of the numbers from 1 to 10.<br>
* In the sixth solution, we will use the code block below. This code adds the numbers from 1 to 10, squares the sum and prints the result to the screen. This type of calculation often represents an example of Gauss's sum formula in mathematics. The formula ((n * (n + 1)) / 2)^2 represents the square of the sum of the numbers from 1 to n.

```
Console.Write(Math.Pow(((10 * (10 + 1)) / 2), 2));
```

![Screenshot_98](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/f127510c-7e6f-4c5a-9ff9-ed7fcffc710e)


###### Question3 Solution7
TR
* Soru 3 te bizden istenilen görev 1'den 10'a kadar olan sayıların küplerinin toplamını bulan projeyi yapmak.<br>
* Yedinci çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Bu C# kod bloğu, 1'den 10'a kadar olan sayıların küplerini toplar ve her adımda bir dize oluşturarak işlemleri takip eder ve en sonunda toplamı ekrana yazdırırız.

EN
* The task requested from us in Question 3 is to make a project that finds the sum of the cubes of the numbers from 1 to 10.<br>
* In the seventh solution we will do it using the code block below. This C# code block adds the cubes of numbers from 1 to 10 and we follow the operations by creating a string at each step and finally print the sum to the screen.



```
int i = 1;
double totalresult = 0;
string result = " ";

while (i<=10)
{
    totalresult += Math.Pow(i, 3);

    if (i != 10)
        result += $"{i}³ +";
    else
        result += $"{i}³ = {totalresult}";

    i++;
}
Console.WriteLine(totalresult);

```

![Screenshot_98](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/f127510c-7e6f-4c5a-9ff9-ed7fcffc710e)








