
TR
* Soru 8 de bizden istenilen görev girilen pozitif sayının kaç basamaklı olduğunu söyleyen projeyi yapmak.<br>
* Birinci çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı pozitif sayı girişi yapacak. for döngüsü yardımıyla sayının kaç basamaklı olduğunu hesaplayacağız ve sonunda ekrana kaç basamaklı olduğunu yazdıracağız.
* Bir sayının kaç basamaklı olduğunu öğrenmek için sayıyı 10'a böleriz. Bu mantıkla örnek veriyorum 36 sayısı'nın 2 basamaklı 200 sayısı'nın  3 basamaklı  olduğunu öğrenmiş oluruz. 


EN
* The task requested from us in Question 8 is to make a project that tells how many digits the entered positive number has.<br>
* In the first solution, we will do it using the code block below. The user will enter a positive number. With the help of the for loop, we will calculate how many digits the number has and finally print how many digits it has on the screen.
* To find out how many digits a number has, we divide the number by 10. Using this logic as an example, we can learn that the number 36 has 2 digits and the number 200 has 3 digits.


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




# Question8 Solution2
TR
* Soru 8 de bizden istenilen görev girilen pozitif sayının kaç basamaklı olduğunu söyleyen projeyi yapmak.<br>
* İkinci çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı pozitif bir tam sayı girecek. Basamak sayısını hesaplamak için for ile sonsuz bir döngü oluşturacağız ve son olarak girelen sayının kaç basamaklı olduğunu ekrana yazdıracağız. 
* Bir sayının kaç basamaklı olduğunu öğrenmek için sayıyı 10'a böleriz. Bu mantıkla örnek veriyorum 36 sayısı'nın 2 basamaklı 200 sayısı'nın  3 basamaklı  olduğunu öğrenmiş oluruz. 



EN
* The task requested from us in Question 8 is to make a project that tells how many digits the entered positive number has.<br>
* In the second solution, we will do it using the code block below. The user will enter a positive integer. To calculate the number of digits, we will create an infinite loop with for and finally print the number of digits of the entered number on the screen.
* To find out how many digits a number has, we divide the number by 10. Using this logic as an example, we can learn that the number 36 has 2 digits and the number 200 has 3 digits.


```

Console.WriteLine("Please enter the number you want to know the number of digits.");
int number = Convert.ToInt32(Console.ReadLine());

int conclusion = 0;
int _number = number;
for (; ; )  //In this way, an infinite loop can be created. 
{
    number /= 10;
    conclusion++;
    if (number < 10)
        break;
}
conclusion++;
Console.WriteLine($"{_number} the number {conclusion} place value of number");

```


![Screenshot_118](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/f427f7bf-d001-405d-95b4-ce7d71bc07d2)





## Question8 Solution3
TR
* Soru 8 de bizden istenilen görev girilen pozitif sayının kaç basamaklı olduğunu söyleyen projeyi yapmak.<br>
* Üçüncü  çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı pozitif bir sayı girişi yapacak. Sonsuz bir while döngüsü yardımıyla girilen sayının kaç basamaklı olduğunu öğreneceğiz ve sonunda sayının kaç basamaklı olduğunu ekrana yazdıracağız. Girilen sayının kaç basamaklı olduğunu öğrenmek için de sayıyı 10'a böleceğiz. 



EN
* The task requested from us in Question 8 is to make a project that tells how many digits the entered positive number has.<br>
* In the third solution we will do it using the code block below. The user will enter a positive number. With the help of an endless while loop, we will find out how many digits the entered number has and finally print how many digits the number has on the screen. To find out how many digits the entered number has, we will divide the number by 10.

```


Console.WriteLine("Please enter the number you want to know the number of digits.");
int number = Convert.ToInt32(Console.ReadLine());
int _number = number;
int conclusion = 1;

while (true)
{
    number/= 10;
    conclusion++;
    if (number < 10)
        break;
}

Console.WriteLine($"{_number} the number {conclusion} place value of number");

```



![Screenshot_119](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/6dbf911e-ecba-4aeb-8c02-d928d4e5f770)




### Question8 Solution4 
TR
* Soru 8 de bizden istenilen görev girilen pozitif sayının kaç basamaklı olduğunu söyleyen projeyi yapmak.<br>
* Dördüncü çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı pozitif bir sayı girecek. While döngüsü kullanacağız ama döngü 10'dan büyük veya eşit olduğunda çalışacak. Sonunda da girilen sayının kaç basamaklı olduğunu ekrana yazdıracağız. 



EN
* The task requested from us in Question 8 is to make a project that tells how many digits the entered positive number has.<br> 
* In the fourth solution we will do it using the code block below. The user will enter a positive number. We will use a while loop, but the loop will run when it is greater than or equal to 10. Finally, we will print the number of digits of the entered number on the screen.


```

Console.WriteLine("Please enter the number you want to know the number of digits.");
int number = Convert.ToInt32(Console.ReadLine());
int _number = number;
int conclusion = 1;

while (number>=10)
{
    number /= 10;
    conclusion++;
    
        
}

Console.WriteLine($"{_number} the number {conclusion} place value of number");

```




![Screenshot_120](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/d5000599-02bb-4abf-8713-ba6faae12ce4)





#### Question8 Solution5
TR
* Soru 8 de bizden istenilen görev girilen pozitif sayının kaç basamaklı olduğunu söyleyen projeyi yapmak.<br>
* Beşinci çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Kullanıcı pozitif bir sayı girecek. Do while döngüsü yardımıyla işlemi gerçekleştirip en sonunda ekrana sayının kaç basamaklı olduğunu yazdırırız. Girilen sayının kaç  basamaklı olduğunu öğrenmek için sayıyı 10'a böleriz. 





EN
* The task requested from us in Question 8 is to make a project that tells how many digits the entered positive number has.<br>
* In the fifth solution we will do it using the code block below. The user will enter a positive number. We perform the operation with the help of the do while loop and finally print how many digits the number has on the screen. To find out how many digits the entered number has, we divide the number by 10.

```


Console.WriteLine("Please enter the number you want to know the number of digits.");
int number = Convert.ToInt32(Console.ReadLine());

int _number = number;
int conclusion = 0;

do
{
    number /= 10;
   conclusion++;
        
} while (number>=10);
//conclusion++;
Console.WriteLine($"{_number} the number {++conclusion} place value of number");

```

![Screenshot_121](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/b4c8aec6-5b55-4ea7-bd4b-50a75079289f)



##### Question8 Solution6 
TR
* Soru 8 de bizden istenilen görev girilen pozitif sayının kaç basamaklı olduğunu söyleyen projeyi yapmak.<br>
* Altıncı çözümünde aşağıdaki kod bloğu kullanarak yapacağız. Kullanıcı pozitif bir sayı girecek  ardından girilen sayının kaç basamaklı olduğunu bir fonksiyon aracılığıyla hesaplar ve sonucu ekrana yazdırır.



EN
* The task requested from us in Question 8 is to make a project that tells how many digits the entered positive number has.<br>
* In the sixth solution we will do it using the following code block. The user will enter a positive number, then a function calculates how many digits the entered number has and prints the result on the screen.

```

Console.WriteLine("Please enter the number you want to know the number of digits.");
int number = int.Parse(Console.ReadLine());
int conclusion = NumberOfDigits(number);
NumberOfDigits(number);
if (number < 10)
    Console.WriteLine($"{number}  = {conclusion}");
else Console.WriteLine($"{number} number of digits of the number = {++conclusion}");

static int NumberOfDigits(int number)
{

    number /= 10;
    if (number >= 10)
        return 1 + NumberOfDigits(number);
    return 1;
}

```



![Screenshot_122](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/95bac919-14ac-4995-a0cf-6d49ac011ddc)



###### Question8 Solution7 
TR
* Soru 8 de bizden istenilen görev girilen pozitif sayının kaç basamaklı olduğunu söyleyen projeyi yapmak.<br>
* Yedinci çözümde aşağıdaki kod bloğunu kullanarak yapacağız.Bu C# kod bloğu, kullanıcıdan bir tamsayı girmesini bekler, ardından girilen sayının kaç basamaklı olduğunu ToString().Length ifadesini kullanarak hesaplar ve sonucu ekrana yazdırır. 



EN 
* The task requested from us in Question 8 is to make a project that tells how many digits the entered positive number has.<br>
* In the seventh solution, we will use the following code block. This C# code block expects the user to enter an integer, then calculates how many digits the entered number is using the ToString().Length expression and prints the result to the screen.


```

Console.WriteLine("Please enter the number you want to know the number of digits.");
int number = Convert.ToInt32(Console.ReadLine());

Console.WriteLine($"{number} place value of number{number.ToString().Length}");

```


![Screenshot_123](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/3703602c-62d4-409e-a7ec-a41566fc6f2c)









