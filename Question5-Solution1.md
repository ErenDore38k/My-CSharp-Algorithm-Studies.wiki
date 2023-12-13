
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



