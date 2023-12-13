
TR
* Soru 7 de bizden istenilen görev pozitif sayılarda bölme işlemini çıkarma kullanarak yapan projeyi yazmak.<br>
* Birinçi çözümünde aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözümde kullanıcı 2 pozitif sayı girecek. Sonra for döngüsü yardımıyla işlemi yapıp ekrana yazdıracağız. 
* Bölme işleminde  olan kalanıda yazdırıyoruz işlem sonucunda. 


EN
* The task requested from us in Question 7 is to write a project that performs division of positive numbers using subtraction.<br>
* In the first solution, we will do it using the code block below. In this solution the user will enter 2 positive numbers. Then, we will perform the operation with the help of a for loop and print it to the screen.
* As a result of the division process, we print the remainder.


```

Console.WriteLine("Please enter the number you want to divide.");
double number1 = Convert.ToDouble(Console.ReadLine());

Console.WriteLine("Please enter the number you will divide.");
double number2  = Convert.ToDouble(Console.ReadLine());

double _number1  = number1;


double conclusion= 0;
double remainder = 0;


for (int i = 0; i <_number1; i++)
{
    number1 -= number2;
    conclusion++;
    if (number1 < number2)
    {
        remainder = number1;
        break;
    }
        
}
Console.WriteLine($"{_number1}/{number2} = {conclusion} | remainder = {remainder}");

```


![Screenshot_114](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/b7903574-80e3-402a-8c84-3ed8cbe7c89c)
