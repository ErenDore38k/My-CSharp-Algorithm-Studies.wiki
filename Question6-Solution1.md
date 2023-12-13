
TR
* Soru 6 da bizden istenilen görev pozitif sayılarda çarpma işlemini toplama kullanarak bulan projeyi yapmak.<br>
* Birinci çözümünde aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı iki pozitif sayı girecek. Çarpma işlemi için for döngüsünü kullanacağız. asaResultOfImpact adlı değişken başlangıçta 0 olarak atanır.
for döngüsü, number1 kez döner ve her adımda asaResultOfImpact değişkenine number2 eklenir.<br>
Bu işlem, aslında number1 sayısının number2 ile çarpılması işlemine eşdeğerdir. En sonda ise sonucu ekrana yazdıracağız. 
* 3.3 = 9 
* 3+3+3 = 9 

EN
* The task requested from us in Question 6 is to make a project that finds multiplication of positive numbers using addition.<br>
* In the first solution, we will do it using the code block below. The user will enter two positive numbers. We will use the for loop for multiplication. The variable named asaResultOfImpact is initially set to 0.
The for loop returns number1 times and number2 is added to the asaResultOfImpact variable at each step.<br>
This process is actually equivalent to multiplying number1 by number2. Finally, we will print the result to the screen.


```
Console.WriteLine("Please enter a positive number.");
int number1 = Convert.ToInt32(Console.ReadLine());

Console.WriteLine("Please enter a positive number.");
int number2  = Convert.ToInt32(Console.ReadLine());

int asaresultofimpact = 0;

for (int i = 0; i < number1; i++)
{
    asaresultofimpact += number2;
}

Console.WriteLine($"{number1}x{number2} = {asaresultofimpact}");
```



![Screenshot_108](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/9162c60d-1716-492c-88b5-8969a61d53ed)




# Question6 Solution2
TR
* Soru 6 da bizden istenilen görev pozitif sayılarda çarpma işlemini toplama kullanarak bulan projeyi yapmak.<br>
* İkinci çözümde ise aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı 2 pozitif sayı girecek. asaResultOfImpact adlı değişkene, number1 * number2 ifadesi ile çarpma işlemi sonucu atanır.
Aynı değeri içeren additionResult adlı bir ikinci değişken oluşturulur.Çarpma işleminin sonucu olan asaResultOfImpact değeri ekrana yazdırılır.
İkinci çözümde ise aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı 2 pozitif sayı girecek. asaResultOfImpact adlı değişkene, number1 * number2 ifadesi ile çarpma işlemi sonucu atanır.



EN
* The task requested from us in Question 6 is to make a project that finds multiplication of positive numbers using addition.<br>
* In the second solution, we will do it using the code block below. The user will enter 2 positive numbers. The variable named asaResultOfImpact is assigned as a result of multiplication with the expression number1 * number2.
A second variable called additionResult containing the same value is created. The asaResultOfImpact value, which is the result of the multiplication operation, is printed on the screen.


```

Console.WriteLine("Please enter a positive number.");
int number1 = Convert.ToInt32(Console.ReadLine());

Console.WriteLine("Please enter a positive number.");
int number2 = Convert.ToInt32(Console.ReadLine());

int asaresultofimpact =  number1*number2;
int additionresult = asaresultofimpact ;

Console.WriteLine($"{number1} * {number2}  = {asaresultofimpact}");
```


 

![Screenshot_109](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/49271551-ebee-4264-9973-ce338ca78af3)


## Question6 Solution3 
TR
* Soru 6 da bizden istenilen görev pozitif sayılarda çarpma işlemini toplama kullanarak bulan projeyi yapmak.<br>
* Üçüncü çözümünde aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı ilk olarak 2 tane pozitif sayı girecek.Sonra while döngüsü yardımıyla işlemi gerçekleştirip ekrana yazdıracağız.



EN
* The task requested from us in Question 6 is to make a project that finds multiplication of positive numbers using addition.<br>
* In the third solution, we will do it using the code block below. First, the user will enter 2 positive numbers. Then, we will perform the operation with the help of a while loop and print it on the screen.


```

Console.WriteLine("Please enter the first number.");
int number1 = Convert.ToInt32(Console.ReadLine());

Console.WriteLine("Please enter the second number.");
int number2 = Convert.ToInt32(Console.ReadLine());

int counter = number2;
int conclusion = 0;

while (counter>0)
{

    conclusion += number1;
    counter--;
}

Console.WriteLine($"{number1}x{number2} = {conclusion}");

```




![Screenshot_110](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/4486ee38-ed61-4335-a156-ffc79acac221)



### Question6 Solution4
TR
* Soru 6 da bizden istenilen görev pozitif sayılarda çarpma işlemini toplama kullanarak bulan projeyi yapmak.<br>
* Dördüncü çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözümde kullanıcı 2 tane pozitif sayı girecek. Sonra do while döngüsü yardımıyla işlemi yapıp sonucu ekrana yazdıracağız. 





EN
* The task requested from us in Question 6 is to make a project that finds multiplication of positive numbers using addition.<br>
* In the fourth solution we will do it using the code block below. In this solution, the user will enter 2 positive numbers. Then, we will perform the operation with the help of the do while loop and print the result to the screen.


```

Console.WriteLine("Please enter the first number.");
int number1 = Convert.ToInt32(Console.ReadLine());

Console.WriteLine("Please enter the second number.");
int number2 = Convert.ToInt32(Console.ReadLine());

int counter = number2;
int conclusion = 0;

do
{
    conclusion += number1;
    counter--;
} while (counter > 0);

Console.WriteLine($"{number1}x{number2} = {conclusion}");

```



![Screenshot_112](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/21174fd5-4caf-4c95-8123-0facdb1703bc)





