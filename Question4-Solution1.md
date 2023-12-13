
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


# Question4 Solution2 
TR
* Soru 4 te bizden istenilen görev doğum tarihi girilen kişinin yaşını hesaplayan projeyi yapmak.<br>
* İkinci çözümünde aşağıdaki kod bloğunu kullanarak yapacağız. Bu C# kod bloğu, kullanıcıdan doğum tarihini alarak günümüze kadar olan yaşını hesaplar. Bu hesaplama, doğum tarihi ile bugünkü tarih arasındaki yılları kullanır.


EN
* The task requested from us in Question 4 is to make a project that calculates the age of the person whose date of birth is entered.<br>
* In the second solution, we will do it using the code block below. This C# code block calculates the user's age to date by taking the date of birth from the user. This calculation uses the years between your birth date and today's date.

```

Console.WriteLine("Please enter your date of birth.");
DateTime dateofbirth =  DateTime.Parse(Console.ReadLine());
DateTime today = DateTime.Now;

int age = today.Year - dateofbirth.Year;

if (dateofbirth > today.AddYears(-age))
    age--;
Console.WriteLine(age);
```




![Screenshot_101](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/70212867-018d-4562-b572-53814fc3874e)


## Question4 Solution3
TR
* Soru 4 te bizden istenilen görev doğum tarihi girilen kişinin yaşını hesaplayan projeyi yapmak.<br>
* Üçüncü çözümde aşağıdaki kod bloğunu kullanarak yapacağız. Bu çözümden kullanıcıdan doğum tarihini girmesini isteriz.Sonra yaşını hesaplar ve ekrana yazdırırız.
* Bu çözümde yaşını hesaplarken bir sonraki yaşına ne zaman gireceğini de söyler. Kaç gün kaldı .



EN
* The task requested from us in Question 4 is to make a project that calculates the age of the person whose date of birth is entered.<br>
* In the third solution we will do it using the code block below. In this solution, we ask the user to enter his date of birth. Then we calculate his age and print it on the screen.
* In this solution, while calculating your age, it also tells you when you will reach your next age. How many days left .

```
Console.WriteLine("Please enter your date of birth.");
DateTime dateofbirth = DateTime.Parse(Console.ReadLine());

int day = (DateTime.Now - dateofbirth).Days;

int age = day / 365;
int remainder = day / 365;
Console.WriteLine($"age : {age}| {age + 1} Number of days remaining to your age :{365 +(age*1/4) - remainder}");
```


![Screenshot_102](https://github.com/ErenDore38k/My-CSharp-Algorithm-Studies/assets/148984870/d8d1046c-0fc2-4acc-bf57-c161d0668aa4)





