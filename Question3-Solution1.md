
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
